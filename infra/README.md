# Infrastructure

Terraform for GCP, laid out as the PRD describes. Phase 1 provisions only the worker side:

- Cloud SQL (private IP)
- the worker on Cloud Run
- Scheduler → Pub/Sub → push, with dead-letter queues
- Secret Manager
- Artifact Registry
- the billing kill switch
- alerts

Web and the load balancer (`edge`) come in Phase 2, and Model Armor in Phase 3.

```
bootstrap/        state bucket + Workload Identity Federation for GitHub Actions (applied once, by hand)
envs/dev/         the dev environment (applied by CI on merge to main)
modules/          project, network, database, security, cloud_run_service, scheduling,
                  billing_guard, observability
```

## First-time setup (dev)

You need a GCP project with billing enabled, `gcloud` logged in as an owner, Billing Account
Administrator on the billing account (for the budget), and Terraform 1.9 or newer. Terraform
uses Application Default Credentials, not your `gcloud` login:

```bash
gcloud auth application-default login
```

The dev provider sets `billing_project` and `user_project_override`, so API quota is billed to
the project itself; you don't need to set an ADC quota project (the provider ignores it anyway).

`PROJECT` is the project **id** (e.g. `humbled-514915`), not its name or number. Steps 1–3
run locally; CI takes over applies after step 4.

1. **Bootstrap** (local state, once). Keep `infra/bootstrap/terraform.tfstate` safe: it's the
   only copy.

   ```bash
   cd infra/bootstrap
   terraform init
   terraform apply -var project_id=PROJECT -var github_repository=adamfriedl/humbled \
     -var billing_account_id=XXXXXX-XXXXXX-XXXXXX
   ```

   Freshly enabled APIs take a minute to propagate. If an apply fails with "API not enabled" or
   a permission error on a new service, wait and re-run it.

2. **Create the secrets, then add the Anthropic key.** Cloud Run won't start a revision whose
   secret has no version, so this comes before the full apply. `terraform.tfvars` is gitignored;
   don't commit it (a committed tfvars would override the `TF_VAR_*` values CI sets).

   ```bash
   cd infra/envs/dev
   cp terraform.tfvars.example terraform.tfvars   # fill in, project_id included
   terraform init -backend-config=bucket=PROJECT-tfstate
   terraform apply -target=module.security
   printf '%s' "$ANTHROPIC_API_KEY" | gcloud secrets versions add anthropic-api-key --data-file=- --project PROJECT
   ```

3. **Apply everything** locally, from `infra/envs/dev`: `terraform apply`. Cloud SQL and the
   private service connection take 10–15 minutes. The worker starts on a placeholder image;
   the dead-letter queues stay empty in the meantime, because the placeholder answers 200.

4. **Hand over to CI.** Only now set these GitHub repository **variables** (Settings → Secrets
   and variables → Actions → Variables, not Secrets). The deploy workflow skips every job until
   they exist; once set, every merge to main runs `terraform apply`. They must be
   repository-level, not on an environment, because the PR plan job doesn't run in one:

   | variable                         | value                                                                             |
   | -------------------------------- | --------------------------------------------------------------------------------- |
   | `GCP_PROJECT_ID`                 | the project id                                                                    |
   | `GCP_WORKLOAD_IDENTITY_PROVIDER` | bootstrap output `workload_identity_provider`                                     |
   | `GCP_DEPLOYER_SERVICE_ACCOUNT`   | bootstrap output `deployer_service_account`                                       |
   | `TF_STATE_BUCKET`                | bootstrap output `state_bucket`                                                   |
   | `GCP_BILLING_ACCOUNT_ID`         | the billing account (enables the CR-8 kill switch)                                |
   | `GCP_REGION`                     | optional, defaults to `us-central1`                                               |
   | `ALERT_EMAILS`                   | optional, one address or a JSON list such as `["a@example.com", "b@example.com"]` |

   Also create a GitHub environment named `dev`. The deploy job runs in it, so you can add
   protection rules later. From here the deploy workflow (`.github/workflows/deploy.yml`)
   builds the real worker image and deploys it by digest on every merge to main, and pull
   requests get a `terraform plan` comment.

5. **Lock files:** the first `terraform init` on a machine with normal registry access writes
   `.terraform.lock.hcl` in `bootstrap/` and `envs/dev/`. Add the other platforms and commit them:

   ```bash
   terraform providers lock -platform=linux_amd64 -platform=darwin_arm64
   ```

6. **Anthropic spend limit:** set a monthly limit in the Anthropic Console (CR-8). It's the one
   piece that isn't Terraform.

## Custom domain for the web app (optional)

The web app is public on its `run.app` URL (`terraform output web_url`) as soon as it deploys.
To serve it on a domain such as `dev.humbled.cv` (ADR 0014):

1. **Prove you own the domain.** In [Google Search Console](https://search.google.com/search-console),
   add a _Domain_ property for `humbled.cv` and create the TXT record it asks for at your DNS host.
2. **Let the deployer use it.** In Search Console → Settings → Users and permissions, add the
   deployer service account (`GCP_DEPLOYER_SERVICE_ACCOUNT`) as an **Owner**. Cloud Run only maps
   domains whose owners include the identity that runs Terraform.
3. **Turn it on:** set the `WEB_DOMAIN` repository variable to `dev.humbled.cv`. The next deploy
   creates the mapping; `terraform output web_dns_records` lists the record to add, normally
   `CNAME dev → ghs.googlehosted.com.`
4. **Add that record with the proxy off** ("DNS only" in Cloudflare). Google issues the
   certificate within about 15 minutes to a day, and only while the name points straight at it.

## Pausing

Dev is **paused** while `paused = true` (the default in `envs/dev/variables.tf`):

- Cloud SQL is stopped (`activation_policy = "NEVER"`). No instance charges; its disk (10 GB
  SSD) and backups are still billed, roughly $2 to $3 a month. All data is kept.
- Every Scheduler job is paused, including `web-keep-warm`, so the worker makes no LLM calls
  and both Cloud Run services scale to zero.
- The web app is still deployed but errors without its database.

The deploy workflow applies this on the next merge to main, like any infra change. While
paused, deploys run `terraform apply` and skip building and rolling out images: a new revision
can't pass its startup probe with the database stopped.

**Resume:** start the instance first, then flip the switch. A stopped instance can make
Terraform's refresh of its users and databases fail, so don't rely on the apply to start it.

```bash
gcloud sql instances list --project PROJECT            # the name is humbled-<suffix>
gcloud sql instances patch INSTANCE --activation-policy=ALWAYS --project PROJECT
```

Then set `paused` to `false` in `envs/dev/variables.tf` and merge; that deploy rolls out the
current images again. While paused, prefer not to merge other changes under `apps/`,
`packages/`, `content/` or `infra/`: each merge runs a deploy, and its `terraform apply`
refreshes the stopped instance.

To stop paying for storage too, `terraform destroy` (below) removes everything billable,
including the database and its data.

## Teardown

`terraform destroy` in `envs/dev` removes everything billable. Deletion protection is off in
dev. Two waits are normal:

- Cloud Run's direct VPC egress holds `serverless-ipv4-*` addresses in the subnet for up to a
  couple of hours after the service is deleted, so the subnet fails with
  `resourceInUseByAnotherResource`. Wait, and run `terraform destroy` again.
- Cloud SQL releases its side of the private-services peering lazily. The connection is
  abandoned on destroy; if the network then refuses to delete, remove the peering yourself:
  `gcloud compute networks peerings delete servicenetworking-googleapis-com --network humbled`.

What stays behind: the state bucket and WIF pool from `bootstrap/`, and the `gcf-artifacts`
repository and `gcf-v2-sources-*` bucket that Cloud Functions creates outside Terraform. Both
are recreated on the next apply and sit inside the free tier.

On a fresh apply, an alert policy can fail with "Cannot find metric(s)": a new log-based metric
takes up to 10 minutes to become usable. Wait, and run `terraform apply` again.

## Checks

CI runs `terraform fmt`, `validate`, `tflint` and `checkov` on every PR, plus the kill-switch
tests. Every checkov skip is inline with its reason.
