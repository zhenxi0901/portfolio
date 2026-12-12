# Li ZhenXi: portfolio site

A personal site that is itself a small production service. The front end shows the work; the
back end, the pipeline and the monitoring are the work.

**Live:** https://portfolio-emsghin2iq-as.a.run.app (Cloud Run, asia-southeast1)

- **Run like production:** an SLO measured from outside, a pipeline that holds or rolls back a bad release, postmortems, and this month's bill.
- **Claims under test:** what the site says about itself is checked by a workflow, after every deploy and through the day, and one claim is false on purpose (`/evidence`).
- **Things to try:** unplug any part of it in your own tab (the map on the home page), break it with real faults (`/break`), size a GPU for agents (`/research#capacity`), or debug the server in a Codespace.
- **The work behind it:** the two platforms I run at Primustech and my final-year research on serving LLM agents, a chapter each.

[![ci](https://github.com/zhenxi0901/portfolio/actions/workflows/ci.yml/badge.svg)](https://github.com/zhenxi0901/portfolio/actions/workflows/ci.yml)
[![deploy](https://github.com/zhenxi0901/portfolio/actions/workflows/deploy.yml/badge.svg)](https://github.com/zhenxi0901/portfolio/actions/workflows/deploy.yml)
[![Uptime from Google Cloud uptime checks](https://img.shields.io/endpoint?url=https%3A%2F%2Fportfolio-emsghin2iq-as.a.run.app%2Fapi%2Fbadge%2Fuptime)](https://portfolio-emsghin2iq-as.a.run.app/status)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/zhenxi0901/portfolio/badge)](https://scorecard.dev/viewer/?uri=github.com/zhenxi0901/portfolio)

![The hero: a live map of the request that loaded the page, and what keeps watch over it](docs/screenshots/hero.webp)

## What you will find on it

Three things I work on, each with a chapter of its own: the **building IoT platform** I run on GKE
(`/iot`) and the **AI agent platform** I run on Cloud Run (`/ai`), both at Primustech, and **ARIES agent
benchmarks**, my final-year project at NTU (`/research`). The home page is short on purpose: who I am,
what I am doing now, each chapter with its number, and the ways into the site's own operations. Writing and
postmortems are at `/writing`, experience and the Ask console at `/about`, and the one-page version the
site used to be is kept at `/v1` ([ADR 11](docs/adr/0011-chapters-not-one-page.md)).

Four things to try: **unplug something** (the map on the home page), which takes one part of the site away in your own tab and says
what is lost, what still works, how it comes back and why that is accepted; **break it yourself** (`/break`), which injects delays
and 503s into your own requests on the live server and lets four client strategies cope with them; **what it costs** (`/cost`), this month's bill from the service's own
meters at Google's list prices; and a **capacity lab** (`/research#capacity`) that sizes a GPU for long-running agents from my
FYP's numbers. Or debug this server yourself:

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/zhenxi0901/portfolio?ref=drill/01&quickstart=1)

That opens the [break-fix drill](https://github.com/zhenxi0901/portfolio/tree/drill/01/drills/01) on the `drill/01` branch: this Go
server with one bug planted in it, real traffic, and a check that grades the fix (`make drill`, find it, `make check`).

| ![Map of the AI agent platform, with a request walking through it](docs/screenshots/ai-platform-map.webp) | ![A Grafana-style SLO board after a simulated incident](docs/screenshots/slo-board.webp) |
|---|---|
| **Follow a request** through the AI agent platform: agents, RAG, GPU reranker, models, traces, and which parts are mine. | **SLOs and error budgets** for the IoT platform, with multi-window burn-rate alerts and a replayable incident. |
| ![A Langfuse-style trace of one agent request](docs/screenshots/request-trace.webp) | ![The cost review as seven moves](docs/screenshots/cost-review.webp) |
| **Inside one request**: where an agent answer's time and tokens go. | **Cost review**: an estimated 15% off cloud spend from six moves, with a seventh in review, each with its before and after and the trade-off on record. |
| [![A case study page: the numbers, then the working model](docs/screenshots/case-page.webp)](https://portfolio-emsghin2iq-as.a.run.app/work/reaper) | [![A postmortem page: impact in numbers, then the write-up](docs/screenshots/postmortem.webp)](https://portfolio-emsghin2iq-as.a.run.app/postmortems/contact-form) |
| **A page per case study** (`/work/<case>`): the numbers, the same working model, the full write-up, and links into the deeper sections. | **Postmortems** (`/postmortems/<slug>`): blameless write-ups of what went wrong running this site, with times and counts from the commits, the CI history and Cloud Run's request logs. |
| [![The on-call drill, paged and investigating](docs/screenshots/oncall-drill.webp)](https://portfolio-emsghin2iq-as.a.run.app/oncall) | [![DORA metrics for this site, from its own deploy history](docs/screenshots/delivery.webp)](https://portfolio-emsghin2iq-as.a.run.app/status) |
| **Go on call** (`/oncall`): two simulated pages, stale telemetry on the IoT platform or slow answers on the AI agent platform. Every look and action costs minutes while the error budget burns, and you get a postmortem of your own response; the site's terminal runs them as text too (`oncall`). | **How this site ships**: DORA's four keys for this repository, computed by the pipeline from its own commits and deploy runs and baked into the image it deploys. |
| [![Break it yourself: a retry run against 30% errors, every attempt on a timeline](docs/screenshots/break.webp)](https://portfolio-emsghin2iq-as.a.run.app/break) | [![What it costs: the month's receipt and where the money goes](docs/screenshots/cost.webp)](https://portfolio-emsghin2iq-as.a.run.app/cost) |
| **Break it yourself** (`/break`): delays and 503s injected into your own requests on the live server, and four clients against them: give up, retry with jittered backoff, a circuit breaker, hedging. | **What it costs** (`/cost`): the month so far as a receipt, from the service's own meters at list prices, with where the money goes, a what-if for a busy day, and what caps the bill. |
| [![A console on the site calling its own MCP server](docs/screenshots/agents.webp)](https://portfolio-emsghin2iq-as.a.run.app/agents) | [![The site's claims and what became of them when they were last tested](docs/screenshots/evidence.webp)](https://portfolio-emsghin2iq-as.a.run.app/evidence) |
| **Ask it with your own agent** (`/agents`): the site is an MCP server. Add one URL to Claude, Cursor or any MCP client, or call the tools from the console on the page. `curl` on the home page gets a text card. | **Evidence** (`/evidence`): every headline claim, sorted by whether you can check it live, on public record, or not at all because the work is private. The first two kinds are tested, each claim shows what its test saw, and one claim is false on purpose. |
| [![The map with Cloud Run unplugged, and what that costs](docs/screenshots/unplug.webp)](https://portfolio-emsghin2iq-as.a.run.app/) | [![The site's terminal, with the SLO and the deploys read from the live API](docs/screenshots/terminal.webp)](https://portfolio-emsghin2iq-as.a.run.app/?terminal) |
| **Unplug something** (the map on the home page): take one part of the site away in your own tab. Every page then shows what it would really do without it, and the caption says what is lost, what still works, how it comes back and why that is accepted. | **The terminal** (press `` ` `` anywhere, or `/?terminal`): a shell in the page over the live API, with the status, the SLO, the bill, the deploys and the claims to ask for, and the on-call drill as text. |

```
Browser ──> Cloud Run: one Go binary ──> Next.js static export  (/, /_next/*, /work/*, /oncall, ...)
                                    ├──> JSON API               (/api/status, /api/slo, /api/cost, /api/activity, /api/claims, /api/ask, /api/lab/echo, /api/contact, /api/badge/uptime, /api/card.svg, /api/map.svg)
                                    ├──> MCP server             (/mcp: five read-only tools for AI agents)
                                    ├──> plain text             (/llms.txt, /md/*.md; a text card when the home page is asked for with curl)
                                    ├──> OpenTelemetry spans    (/api/ask) ──> Cloud Trace
                                    └──> Prometheus metrics     (/metrics) ──> Prometheus ──> Grafana (local stack)
Cloud Monitoring uptime checks, 3 regions ──> /api/health; /api/slo reads them back as the site's SLO

CI:     lint, typecheck, tests, parity; build image once ──> smoke, Lighthouse, CVE gates; browser tests ──> push, attest SBOM + provenance
Deploy: find that digest ──> verify attestations ──> error-budget gate ──> new revision, no traffic ──> smoke test it
        ──> traffic to it ──> smoke test live ──> (fails?) traffic back to the previous revision ──> GitHub release
Claims: after each deploy and on a schedule, test what /evidence claims ──> the run's annotations on GitHub ──> /api/claims
Terraform ──> Cloud Run, Artifact Registry, Secret Manager, uptime check, keyless GitHub OIDC deploys
```

## What is in it

| Area | Highlights |
|---|---|
| **Front end** (`web/`) | Next.js 16, React 19, Tailwind CSS v4, Motion, three.js via react-three-fiber. A hero that maps the visitor's own request live (connection setup, first byte and time in Go from the page's own timing, the instance and commit that answered, the uptime checks and SLO watching it), as a list on phones, with six parts that can be unplugged in the visitor's own tab; the 3D "service mesh" hero it replaced is kept on `/v1`; seven playable case studies (pipeline gates with an approval step, a Kafka topic reaper, a ZooKeeper quorum alert, GKE pod and node autoscaling across zones, a remote-control lane with its safety guards, a cache password rolled out in two steps, an agent request's path through the AI platform); **Inside the IoT platform** (hop-by-hop traffic paths and tunnels; SLIs, SLOs and error budgets on a Grafana-style board with a replayable incident; a cause-alert playground for eight failure modes; the investigation route and runbook; a seven-move cost review); **the AI agent platform** (an animated system map with five request journeys, a step-by-step list on small screens, and a "what I own" lens, the AI infrastructure stack layer by layer, a Langfuse-style request trace, what I measure on an LLM service); **research** (FYP charts, where an agent's time goes and what each MCP server costs per call, a prefix-cache explainer, the GPU-over-SSH setup, the Apptainer backend that runs the stack on a supercomputer without root); a page per case study, four postmortems from running this site and three longer write-ups (`/writing/<slug>`), each with its own generated share card, and a sitemap; an **on-call drill** (`/oncall`) that scores a simulated incident response and writes its postmortem; **break it yourself** (`/break`), fault injection on the live server with four client strategies drawn attempt by attempt; **what it costs** (`/cost`), a receipt from the service's own meters with a what-if for traffic spikes; a **capacity lab** in the research chapter for serving agents on one GPU; a **Recently** list on the home page (pull requests merged or in review, releases and new writing, newest first and current between deploys, with the site's own latest deploy under it); a 60-second guided tour (`/?tour`); a **status page** (`/status`) with live state, the site's own SLO and 30-day availability, its DORA metrics, a replay of the latest deploy (every step of the run at its real start and length, sped up), how the site is watched, the incident history and an Atom feed; a **changelog** (`/changelog`) of every release and the commits it shipped, written by the pipeline; twelve **architecture decision records** (`/decisions`, also in `docs/adr`); an **evidence** page (`/evidence`) that sorts the site's claims by whether you can check them live, on public record, or not at all because the work is private, and shows what the test of each saw; a page **for agents** (`/agents`) with a console that sends real MCP requests, `/llms.txt`, and a Markdown copy of every case study, write-up and postmortem under `/md/`; a trace of the visitor's own page load, and of each Ask answer; a **terminal** (press `` ` ``, or `/?terminal`): a shell in the page whose commands (`status`, `slo`, `cost`, `deploys`, `claims`, `ask`, `mcp`, `curl`, `cat work/gke.md`) all read the live API, with tab completion and history, loaded only when first opened; a ⌘K command palette that searches by topic and reaches every page; the chapters in the top bar, or as labelled tabs along the bottom on phones; light and dark themes, set in IBM Plex, with Source Serif 4 for the long reads. Content renders without JavaScript; motion respects `prefers-reduced-motion`. |
| **Back end** (`api/`) | Go 1.27, standard library `net/http`. Serves the static export with immutable caching, content validators (so a rollback reaches a browser that holds the newer page) and build-time brotli/gzip (no per-request compression CPU for pages; API answers of a kilobyte or more are gzipped as they go out). What is slow to read, from Cloud Monitoring and GitHub, is read again in the uptime checks' requests (`internal/fresh`), so visitors are answered from the last reading at once. It serves `/api/status` (live uptime and latency percentiles), `/api/slo` (this site's own availability and error budget, read from Cloud Monitoring with the metadata server's token, standard library only), `/api/cost` (this month's usage from Cloud Monitoring, priced at list prices, read about hourly), `/api/activity` (the home page's Recently list: my pull requests merged or in review in the public repositories it names, never anywhere else, and my releases, baked in at build time and refreshed from GitHub's public API about hourly, keeping the last good list when GitHub refuses), `/api/claims` (what became of each claim on `/evidence` when it was last tested, read back from GitHub's record of the run), `/api/lab/echo` (the delays and 503s a visitor asks for, on their own requests only, capped and rate limited, kept out of the SLO and the live latency), `/api/ask` (BM25 retrieval over the site's own facts, optional LLM on top, cached, rate limited, prompt-injection fenced; traced with OpenTelemetry, exported to Cloud Trace by a small REST exporter, and each answer carries its own trace), `/api/contact` (validation, rate limit, a hidden field that marks likely spam and drops nothing, and delivery to a Discord or Slack webhook before the visitor is told it was sent; a browser without JavaScript can send the form too), `/api/badge/uptime` (a shields.io endpoint for the uptime badge: the 30-day window, or the time since measuring began until it fills), `/api/card.svg` (the live card on my GitHub profile: commit, uptime, error budget, release policy and DORA numbers, drawn by the server itself in light and dark; `/api/card.txt` is the same card as text, and `curl` on the home page gets it instead of HTML), `/api/map.svg` (an animated map of the site's own request path with this instance's live numbers, also for the profile), and `/mcp`: the site as a **Model Context Protocol server** with five read-only tools (`ask`, `search_facts`, `list_topics`, `get_status`, `get_delivery`) over the same facts and live numbers, stateless, speaking the 2026-07-28 revision and the older handshake, with no SDK and no model of its own. `Server-Timing` on every response (server time, Cloud Run revision, and process age on an instance's first visitor request, which the page uses to say "you woke this server up"). CSP and security headers, request IDs, structured logs, graceful shutdown. |
| **Reliability** | A real SLO for the site itself: 99.9% over 30 days, measured by Google Cloud uptime checks every minute from three continents and shown on the page with the error budget left. For the local stack: Prometheus metrics with bounded route labels, recording rules for a 99.5% request SLO, a fast-burn alert that needs both the last hour and the last 5 minutes above 14.4x, latency and abuse alerts (`deploy/prometheus/rules.yml`), and a provisioned Grafana dashboard (`deploy/grafana`). |
| **Delivery** | Multi-stage Dockerfile to a distroless, non-root image of about 50 MB. GitHub Actions: lint, typecheck, build, `go vet`, race-detector tests, a TypeScript/Go parity check, container smoke test, end-to-end tests in Chrome (`e2e/`), Lighthouse budgets, a CRITICAL-CVE gate and govulncheck on the server binary that ships (Go's own database, every severity, standard library included), with every action pinned to a commit SHA. The image is built once: the tests run on it side by side, and CI pushes it only after every one passes and attests its SBOM and build provenance. The deploy refuses an image whose attestations don't verify, holds the release if the site's own error budget is spent (unless the commit is marked `Reliability-fix:`), starts the new revision with no traffic and smoke-tests it at its own URL, then moves traffic and checks again, rolling back to the previous revision on its own unless that passes; a manual **rollback drill** rehearses exactly that in production. Every release becomes a GitHub release with its SBOM and provenance attached. A workflow then tests the site's claims against the live site (`claims/`), and again through the day. Keyless via Workload Identity Federation; only pushes to `main` in this repository deploy, never a fork's pull request. The production image's base images pinned by digest, Dependabot for updates, CodeQL and OpenSSF Scorecard on every push to `main`, Go fuzz tests for the inputs visitors control. |
| **Infrastructure** (`infra/`) | Terraform for Cloud Run (scale to zero, probes, least-privilege runtime identity), Artifact Registry with cleanup policies, Secret Manager for the contact webhook and the optional LLM key, the uptime check behind the SLO (`infra/slo.tf`), Cloud Trace write access for the runtime identity (`infra/tracing.tf`), a read-only identity for the scheduled contact checks (`infra/watch.tf`), and a GitHub OIDC pool limited to this repository's `main` branch. |

Why it is built this way, and what each choice costs, is in the [architecture decision records](docs/adr/README.md).

Every number on the site traces to the CV, Primustech's PR history, the platforms' own docs or the FYP report.
Where the site shows sample data (the SLO board, whose objectives are still proposals, and the request trace),
the page says so. Content lives in `web/src/content/` (`profile.ts`, `products.ts`, `ai-platform.ts`, `slo.ts`, `postmortems.ts`,
`oncall.ts`, `writing.ts`), and `/knowledge.json`, which the Ask console reads, is generated from it at build time.

## Run it

```bash
# Front end only, hot reload (the API widgets fall back gracefully)
cd web && npm install && npm run dev

# The whole thing, production-like: site :8080, Prometheus :9090, Grafana :3001
docker compose up --build
./scripts/smoke.sh http://localhost:8080
./scripts/loadtest.sh http://localhost:8080 2000 32

# API tests in the same Go toolchain as CI, no local Go needed
./api/scripts/test-in-docker.sh
```

### Test results (14 Nov 2026)

| Where | Smoke test | Load test (2,000 requests per endpoint, 32 concurrent) | Server-side p99 |
|---|---|---|---|
| Laptop (WSL 2), Docker Compose | 22/22 | 1,600 to 1,900 req/s per endpoint, 0 errors; client p99 5 ms for pages, 18 ms for `/api/status` | 0.33 ms |

The load generator (one `curl` per request) is the bottleneck: the server's own median is 0.03 ms. The
Ask rate limiter let exactly the per-minute budget through and returned 429 for the rest.

### Browser tests (`e2e/`)

About 600 end-to-end tests (Playwright, in Chrome) run on every image before it can be published. For every page in the sitemap:
headings in order, nothing wider than the screen from 1920 down to 320 px, no dead links, nothing unexpected in the console, no
request to another host, axe (WCAG 2.2 AA and best practice) clean in both themes, and something to read with scripts off. Then what
each page does: the lab's real faults and its four clients, the receipt adding up, the capacity model, the on-call drill, the terminal,
the MCP console, the search, the tour, the printed page, every part that can be unplugged, the claims and what became of them, and the
contact form followed to a stand-in webhook, filled in by Chrome's own autofill among others. The readings that come from Google Cloud
and GitHub are answered by the tests; the server, the pages and everything else are the image's own.

```bash
docker build -t portfolio:local . && bash e2e/serve.sh portfolio:local   # the site on :8080, the stand-in webhook on :8098
cd e2e && npm ci && HOOK_URL=http://localhost:8098 npx playwright test
```

The deploy pipeline runs `scripts/smoke.sh` against the new revision and the live URL on every release, and CI holds each release
to accessibility and SEO of 100 on a page of every kind (and the home and status pages in dark). What the site claims is tested against
the live site: `GITHUB_TOKEN=$(gh auth token) node claims/run.mjs`, with `node --test "claims/*.test.mjs"` for the tests' own tests.

To use the API while running `next dev`, start the container and run the dev server with
`NEXT_PUBLIC_API_BASE=http://localhost:8080` and the container with `ALLOWED_ORIGINS=http://localhost:3000`.

### Optional: an LLM behind the Ask console

Any OpenAI-compatible endpoint works (OpenAI, OpenRouter, DeepSeek, Vertex AI's compatible surface, or a self-hosted SGLang/vLLM server):

```bash
LLM_BASE_URL=https://api.deepseek.com LLM_API_KEY=... LLM_MODEL=deepseek-chat docker compose up
```

Without it, the console answers with retrieval alone, and if the API is unreachable the browser answers from the same facts.

## Deploy to Cloud Run

```bash
cd infra
cp example.tfvars terraform.tfvars   # fill in; ignored by git
terraform init
terraform apply
# then, from `terraform output`, set repository variables GCP_REGION and WIF_PROVIDER, and repository
# secrets GCP_PROJECT and DEPLOYER_SA (secrets, so the public Actions logs mask them)
```

On a push to `main`, CI builds the image once, tests it, and pushes and attests it only if every check passes
(`.github/workflows/ci.yml`). The deploy (`.github/workflows/deploy.yml`) then releases that exact digest:
it verifies the attestations, applies the error-budget gate (`scripts/budget-gate.sh`), starts the revision
with no traffic, runs `scripts/smoke.sh` against its tagged URL, moves traffic, runs the smoke test against
the live URL, and rolls back unless that passes. A manual run releases `main`'s head only if CI has already pushed
a tested image for it; tick **rollback drill** to rehearse the rollback, or give an override reason to release
while the budget is spent. Because the pipeline pins traffic to the revision it checked, a Terraform change to
the service goes live with the next release.

### Contact form messages

On Cloud Run the container's disk is scratch space, so messages are delivered to a Discord (or Slack) webhook
before the visitor is told they were sent; if delivery fails, the form asks them to email instead. On Cloud Run
a missing webhook is refused outright (503) rather than reported as sent; set `CONTACT_REQUIRE_WEBHOOK=false`
to opt out. Why: see the contact-form postmortem on the site. Terraform
creates an empty `portfolio-contact-webhook` secret. Add the webhook URL as a version (it is read from the
terminal, so it never lands in shell history or Terraform state), then turn forwarding on:

```bash
read -rsp "Webhook URL: " URL && printf %s "$URL" | gcloud secrets versions add portfolio-contact-webhook --data-file=- && unset URL
# set enable_contact_webhook = true in terraform.tfvars, then
terraform apply
```

Two scheduled checks keep watching it (`.github/workflows/synthetic.yml`, identity in `infra/watch.tf`): hourly,
Cloud Run's logs are searched for `contact: undelivered` since the previous search, and twice a day a message
marked by a secret token goes through the live form and the real webhook, one of the two with the form's hidden
field filled in: that one must be delivered like any other. A marked message is posted silently and never stored. GitHub starts scheduled runs late (this one about every four hours); because each search starts where the
last one stopped, a late run delays an alert but misses nothing.
A failure fails the workflow, which GitHub emails about. To set up the token, one value in two places:

```bash
TOKEN=$(openssl rand -hex 32)
printf %s "$TOKEN" | gcloud secrets versions add portfolio-contact-synthetic-token --data-file=-
printf %s "$TOKEN" | gh secret set CONTACT_SYNTHETIC_TOKEN && unset TOKEN
terraform output -raw watcher_sa | gh secret set WATCHER_SA
# set enable_synthetic_check = true in terraform.tfvars, then terraform apply; it goes live with the next release
```

## Editing content

Change the files in `web/src/content/`, then regenerate the Go test fixtures and the decision records so
CI's checks pass:

```bash
cd web && npm run build && node scripts/gen-parity.mts && cp out/knowledge.json ../api/internal/ask/testdata/
node scripts/gen-adr.mts   # after editing decisions.ts: rewrites docs/adr
```

`src/content/generated/` holds the pipeline's snapshots (`delivery.json`, `changelog.json`, `activity.json`); CI
rewrites them before each build. By hand, `GITHUB_TOKEN=$(gh auth token) node scripts/delivery-stats.mjs` refreshes
the first two, and `node scripts/activity.mjs` the third (it reads only public data, so it needs no token).

## Credits

Design direction informed by [Taste Skill](https://github.com/Leonxlnx/taste-skill), [Magic UI](https://github.com/magicuidesign/magicui) and its [portfolio](https://github.com/magicuidesign/portfolio), and editorial layouts from [Jiro](https://jiro.build). Built with [Next.js](https://github.com/vercel/next.js), [Tailwind CSS](https://github.com/tailwindlabs/tailwindcss), [shadcn/ui](https://github.com/shadcn-ui/ui) patterns, [Motion](https://github.com/motiondivision/motion), [three.js](https://github.com/mrdoob/three.js), [react-three-fiber](https://github.com/pmndrs/react-three-fiber), [Phosphor Icons](https://github.com/phosphor-icons/react), [Simple Icons](https://github.com/simple-icons/simple-icons) and [cmdk](https://github.com/dip/cmdk). All code here is original.

## Licence

The code is under the [MIT licence](LICENSE). The written content (`web/src/content/`, the case studies,
postmortems and posts) and the images are © Li ZhenXi and not covered by it. The fonts, IBM Plex Sans, IBM Plex
Mono and Source Serif 4, are under the SIL Open Font License.
