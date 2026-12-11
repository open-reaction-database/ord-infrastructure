# editor

Pulumi project for ord-app's editor: ECS Fargate service, a rule on the backend's shared
load balancer, ECR image, and DNS. It has two stacks:

| Stack | URL | Database | Image source |
|---|---|---|---|
| `ord/prod` | `editor.open-reaction-database.org` | `app` | sibling repo on clean `main` |
| `ord/staging` | `editor-staging.open-reaction-database.org` | `app` (prod's) | sibling repo, **any branch** |

Per-environment settings come from stack config (`Pulumi.<stack>.yaml`):
`subdomain`, `database`, `enforce_clean`, `listener_rule_priority`, `cpu`, and
`memory`. Prod uses the defaults, so it needs no config; staging overrides
`subdomain`, `enforce_clean`, and `listener_rule_priority`, and keeps prod's
`database`, `cpu`, and `memory`.

Each stack's ECS cluster is named after its subdomain (`editor`, `editor-staging`).
Prod's target group has a generated name, and staging's is `editor-staging-tg`.

The Auth0 tenant domain and the ORD App client ID come from the
[`auth` stack](../auth/README.md), which owns that client. The image build receives
them as build arguments, which the UI compiles into its bundle, and the task receives
them as environment for the backend's token checks. A checkout of ord-app therefore
needs no `.env` files to build a working image.

## Sizing

Both stacks run the defaults in `__main__.py`, 1 vCPU and 4 GB.

| Setting | Value | Why |
|---|---|---|
| CPU | 1 vCPU | From 2026-11-07 to 2026-12-11, prod's task, then 2 vCPU, averaged 0.25 % of its CPU (ECS's `CPUUtilization`). Its busiest minutes were task starts, at up to 35 %; the busiest from use, two dataset uploads of about 11,100 and 3,400 reactions and their validation, reached 17.7 %. No minute held a full core, which reads 50 % at 2 vCPU. |
| Memory | 4 GB | Over the same period the task used at most 546 MiB. In early October 2026, uploading a 50,688-reaction dataset twice and downloading it in every format while it validated peaked at 1.9 GiB ([#51](https://github.com/open-reaction-database/ord-infrastructure/pull/51)). |

Size up to 2 vCPU, which Fargate pairs with 4 GB or more, when `CPUUtilization` holds
near 100 % for minutes at a time: a validation then holds the only core, and nginx and
the other uvicorn workers share it. In the 30 days before 2026-10-04, validations held a
core for three to four minutes at a time, 23 hours in all
([#41](https://github.com/open-reaction-database/ord-infrastructure/pull/41)).

## Redirect from app.open-reaction-database.org

Prod answers `app.open-reaction-database.org` with a permanent (301) redirect to the
same path and query on `editor.open-reaction-database.org`: a rule on the shared
listener at priority 190, ahead of the editor's own rule at 200, and a Route 53 alias
named `redirect_alias`. Staging redirects no host.

## Database connection

The container gets a **passwordless** `PG_DSN`
(`postgresql+psycopg://ord@<endpoint>:5432/<database>`) as a plain env var and the
password via the `PGPASSWORD` secret (the shared `rds_password`). So switching
environments is just a different database name — no per-environment DSN secret.

## Download link key

ord-app signs its short-lived download links with `DOWNLOAD_LINK_SECRET`, and refuses
to start without it. The stack generates a key per environment, stores it in Secrets
Manager (`download_link_secret`), and injects it into the task as a secret. ECS reads
the secret when a task starts, so a replaced key reaches the service only as its tasks
restart, for example on the next deploy; it invalidates links made in the 30 seconds
before that.

## Visit counts

The stack saves Logs Insights queries over the container's log, in CloudWatch under
**Logs Insights → Saved queries → editor** (`editor-staging` for the staging stack),
defined in [`ord_infrastructure/log_queries.py`](../../ord_infrastructure/log_queries.py):

| Query | Counts |
|---|---|
| Visits and new accounts per day | Sign-ins to the editor (`POST /api/v1/auth/jit-provisioning`, which each load of the app makes once signed in), and accounts created. |
| API calls | Calls to the API, by method and route with its IDs left out, and by whether they succeeded. |

Each reads uvicorn's access lines and the backend's log, so it covers the log's 90 days
at most.

## Staging: bring it up / tear it down

Staging is meant to be ephemeral — stand it up to test a change, destroy it when
done. It builds the image from whatever is checked out in `../../../ord-app`
(the `enforce_clean: false` config relaxes the clean-`main` gate that prod
enforces).

```sh
# Bring up (or update) staging from the current ord-app working tree:
pulumi -C stacks/editor up      --stack ord/staging

# Tear it down (listener rule + ECS + ECR all go; cost returns to ~$0):
pulumi -C stacks/editor destroy --stack ord/staging
```

The **Deploy the editor** workflow also brings staging up or updates it: choose the
`staging` stack and name the ord-app branch, tag, or commit in `ord_app_ref` (see
[Deploying from GitHub Actions](../../README.md#from-github-actions)). Tearing staging
down stays a terminal step.

Auth0 already lists `editor-staging.open-reaction-database.org` as an allowed
callback/logout URL (see `stacks/auth`), so login works against staging without
further changes. Staging uses prod's `app` database, so it reads and writes prod's
data. A branch that adds an Alembic migration needs that migration applied to `app`
before it runs on staging.

> Tearing down staging leaves the Auth0 callback URL in place — only the compute, the
> listener rule, and DNS for staging are removed.
