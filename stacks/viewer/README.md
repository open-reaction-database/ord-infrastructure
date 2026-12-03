# viewer

Pulumi project for the ORD viewer, ord-app's public search and browse site: ECS Fargate service, a rule on the backend's shared load balancer, ECR image, and DNS. It serves the apex, `open-reaction-database.org`, from one stack, `ord/prod`, built from ord-app's `deploy/viewer/Dockerfile` on a clean `main`.

## Corpus

The viewer needs no database. Each task fetches its corpus from Hugging Face when it starts, into `/app/corpus` on the task's ephemeral storage:

- the derived artifacts from [ord-artifacts](https://huggingface.co/datasets/open-reaction-database/ord-artifacts) at `ARTIFACTS_REVISION`, and
- their source datasets from the [ord-data mirror](https://huggingface.co/datasets/open-reaction-database/ord-data) at `SOURCES_REVISION`.

Both are commits, set in `__main__.py`, so every task serves the same corpus. To serve a new build, set both in one PR: the artifacts revision must hold a build that ord-app's pinned ord-schema and RDKit read, and the sources revision must mirror the ord-data commit the build was derived from, which its upload's commit message names. A pair that does not match fails the task at startup. The deploy workflow runs ord-app's preflight (`python -m ord_viewer.preflight`) on the pins first, with the ord-schema and RDKit the image installs, so a pair the new image cannot start on fails the run before anything is deployed; [`ord_infrastructure/pins.py`](../../ord_infrastructure/pins.py) reads them from `__main__.py` for it.

The revisions in place are ord-artifacts `50398a9`, holding the build derived from ord-data `398d734` by ord-schema 0.10.1 at artifact schema version 1 under RDKit 2026.09.3, and the mirror of ord-data `398d734`. They fetch 3.0 GiB of artifacts and 1.2 GiB of sources holding 94 datasets and 2,429,275 reactions (the Hub's listings and the projections' footers at those commits, 2026-12-01).

## Sizing

| Setting | Value | Why |
| --- | --- | --- |
| CPU and memory | 2 vCPU, 16 GiB | In a container capped at 2 CPUs and 15 GiB, opening the full corpus peaked at 7.0 GiB, page cache included (2026-10-17, ord-app `7de6638`). 16 GiB is the most Fargate pairs with 2 vCPU. |
| `ORD_VIEWER_MEMORY_LIMIT` | 10240 MiB | DuckDB's cap: the task's memory less 6 GiB for Python, RDKit, and nginx, so DuckDB spills to disk before the task runs out. |
| Ephemeral storage | 50 GiB | The image's layers, the 4.1 GiB corpus, and DuckDB's spill share it; Fargate's default is 20 GiB. |
| Health-check grace period | 30 minutes | That container passed its health check 9.4 minutes after starting, fetching without a token: 5.6 to fetch the artifacts, 1.0 to fetch the sources, and 2.6 to pair and open. The first Fargate task, also without a token, passed it 5.3 minutes after it began running (2026-10-17). |

A task starts serving only once it has fetched and opened its corpus, so a deploy keeps the old task until the new one passes its health check, `/api/health`. A task whose corpus fails to fetch or open exits, and ECS starts another. Once a deployment's failed tasks reach the threshold of ECS's deployment circuit breaker, ECS rolls the service back to the last deployment that completed, and the `up` fails.

## Secrets

Two optional config secrets each go to Secrets Manager and reach the task as a variable:

| Config key | Variable | Without it |
| --- | --- | --- |
| `anthropic_api_key` | `ORD_ANTHROPIC_API_KEY` | `/api/ask` answers 503; every other route works. |
| `hf_token` | `HF_TOKEN` | The startup fetch's thousands of requests to Hugging Face go unauthenticated, under lower rate limits. A fine-grained, read-only token is enough: the fetch reads only public repositories, so the token serves to identify the account whose rate limits apply. It buys rate-limit headroom, not speed: on Fargate the artifacts took 1.4 minutes to fetch with a token and 1.3 to 1.7 without (2026-10-17). |

The task names each secret's version, so a new value reaches the service on the next `up`, which replaces the running tasks. To set one, from this directory:

```sh
pulumi config set --secret <config key> --stack ord/prod
```

## Visit counts

The stack saves Logs Insights queries over the container's log, in CloudWatch under **Logs Insights → Saved queries → viewer**, defined in [`ord_infrastructure/log_queries.py`](../../ord_infrastructure/log_queries.py):

| Query | Counts |
| --- | --- |
| Visits per day | Full loads of a viewer page by a browser, which happen on arriving or reloading; moving between pages inside the app loads none. |
| Landing pages | The same loads, by the page loaded. |
| Traffic sources | The same loads, by the site the browser says it came from. |
| API calls | Successful calls to the API, by kind and by caller: browser, script, or crawler, as each names itself. |

Each reads nginx's access lines, so it covers the log's 90 days at most. Page loads leave out user agents that name a crawler or a script, and paths that are not the viewer's pages, which scanners try.

## Deploying

```sh
pulumi preview --stack ord/prod
pulumi up      --stack ord/prod
```

The **Deploy the viewer** workflow runs the same commands from GitHub Actions; see [Deploying from GitHub Actions](../../README.md#from-github-actions).

`up` waits for the service to reach a steady state, which includes the new task's cold start, for up to the provider's 20-minute default for an ECS service. If a start outlasts that, `up` fails while ECS goes on starting the task; run `up` again once the service is healthy.

### The apex

This stack owns the apex's Route 53 alias record and priority 100 on the backend's shared HTTPS listener. Another stack holding either makes `up` fail: the listener rule's priority is taken, and the record already exists. Retire that stack before the first `up` here, from its own project directory, and expect the apex to be down until the viewer's first task passes its health check:

```sh
pulumi destroy --stack ord/prod
pulumi stack rm ord/prod
```
