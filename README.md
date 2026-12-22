<h1 align="center"><samp>&gt;_ Ankit Kumar Patel</samp></h1>
<p align="center"><samp>BACKEND SYSTEMS &nbsp; / &nbsp; OBSERVABILITY &nbsp; / &nbsp; NETWORKING</samp></p>

<p align="center">
  <a href="https://ankitpatel-portfolio.vercel.app/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-087F78?style=for-the-badge&amp;logo=github&amp;logoColor=white" /></a>
  <a href="https://ankitpatel-blog.vercel.app/"><img alt="Blog" src="https://img.shields.io/badge/Blog-172536?style=for-the-badge&amp;logo=rss&amp;logoColor=5EEAD4" /></a>
  <a href="https://www.linkedin.com/in/the-ankitkumarpatel/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-172536?style=for-the-badge" /></a>
  <a href="https://huggingface.co/The-AnkitPatel"><img alt="Hugging Face" src="https://img.shields.io/badge/Hugging%20Face-172536?style=for-the-badge&amp;logo=huggingface&amp;logoColor=FFD052" /></a>
  <a href="mailto:ankitkumarpatel357@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-172536?style=for-the-badge&amp;logo=gmail&amp;logoColor=FCA5A5" /></a>
</p>

<p align="center">
  I build backend systems and contribute Go code to <b>OpenTelemetry</b> and <b>Meshery</b>.<br>
  At <b>NIT Uttarakhand</b>, I built <a href="https://leavedesk.nituk.ac.in/">LeaveDesk</a> for student leave approvals and QR gate passes.
</p>

<div align="center">
<table>
<tr>
<td align="center" width="212"><strong>700+ users</strong><br><sub>LeaveDesk · NITUK</sub></td>
<td align="center" width="212"><a href="https://github.com/search?q=is%3Apr+is%3Amerged+author%3AThe-AnkitPatel+is%3Apublic+-user%3AThe-AnkitPatel&amp;type=pullrequests"><strong>11 merged PRs</strong></a><br><sub>4 upstream repositories</sub></td>
<td align="center" width="212"><strong>IIT Roorkee</strong><br><sub>Project intern · 2026</sub></td>
</tr>
</table>
</div>

## Open source

### <img src="https://github.com/open-telemetry.png?size=64" alt="" width="25" align="absmiddle" /> &nbsp;[OpenTelemetry Go](https://github.com/open-telemetry/opentelemetry-go-contrib) &nbsp; <sub><a href="https://github.com/open-telemetry/community/issues/3935">GitHub Organization Member</a> &nbsp; · &nbsp; 6 merged PRs</sub>

I work on OpenTelemetry’s Go libraries, which help developers trace requests and measure service performance. My contributions cover HTTP instrumentation, AWS SDK error reporting and configuration for telemetry exporters.

**Keeping route names in traces and metrics** &nbsp; [#10096](https://github.com/open-telemetry/opentelemetry-go-contrib/pull/10096)

A trace that says only `GET` makes it hard to tell which endpoint was slow. If middleware copied the request, Go’s router recorded the matched route on the copy. The outer handler never saw it.

I added `WithRouteTracking()` and `RouteMiddleware` to `otelhttp`. With tracking enabled, the span shows `GET /items/{id}` and HTTP metrics carry the same route template. My regression tests cover nested routers, handler panics and unmatched requests.

| Package | What changed | Merged |
| :-- | :-- | :-- |
| `otelaws` | Stopped marking `3xx` responses such as S3’s `304 Not Modified` as failed spans. | [#10077](https://github.com/open-telemetry/opentelemetry-go-contrib/pull/10077) |
| `otelconf` | Handled missing and explicit `null` endpoints in OTLP exporter configuration for JSON and YAML. | [#10076](https://github.com/open-telemetry/opentelemetry-go-contrib/pull/10076) |
| `otelhttp` | Documented client metrics and corrected the type accepted by `WithSpanOptions`. | [#10366](https://github.com/open-telemetry/opentelemetry-go-contrib/pull/10366) · [#10365](https://github.com/open-telemetry/opentelemetry-go-contrib/pull/10365) |
| `otelconf` | Documented how to build an SDK from declarative configuration. | [#10432](https://github.com/open-telemetry/opentelemetry-go-contrib/pull/10432) |

### <img src="https://github.com/meshery.png?size=64" alt="" width="25" align="absmiddle" /> &nbsp;[Meshery](https://github.com/meshery/meshery) &nbsp; <sub>3 merged PRs</sub>

- **Concurrent validation** &nbsp; [#24533](https://github.com/meshery/meshery/pull/24533) · Isolated JSON schemas so one request can’t overwrite another request’s validation rules.
- **Prometheus** &nbsp; [#23007](https://github.com/meshery/meshery/pull/23007) · Added an opt-in metrics listener and HTTP middleware controlled by `METRICS_PORT`.
- **CLI resource leaks** &nbsp; [#22724](https://github.com/meshery/meshery/pull/22724) · Closed HTTP response bodies across five `mesheryctl` commands to release sockets and file descriptors.

<details>
<summary><b>More contributions</b> &nbsp; · &nbsp; Google ADK, Kubeflow, MeshSync, Layer5 and Agav</summary>

| Repository | Work | Pull requests |
| :-- | :-- | :-- |
| Google ADK for Go | Proposed tighter transcript budgets and a distinct telemetry label for rejected tool calls. | [#3091](https://github.com/google/adk-go/pull/3091) · [#3090](https://github.com/google/adk-go/pull/3090) |
| Kubeflow Semantic Operator | Proposed handling missed ConfigMap deletes and rejecting non-finite SQL literals. | [#60](https://github.com/kubeflow/semantic-operator/pull/60) · [#61](https://github.com/kubeflow/semantic-operator/pull/61) |
| MeshSync | Proposed applying the watch exclusion list to Tier 3 pipelines. | [#737](https://github.com/meshery/meshsync/pull/737) |
| Layer5 | Updated issue discovery links in two repositories. Both changes merged. | [gowrk2 #26](https://github.com/layer5io/gowrk2/pull/26) · [aliases #22](https://github.com/layer5io/mesheryctl-aliases/pull/22) |
| Agav | Prototyped an interactive PTY shell and an edit engine with turn snapshots. | [#348](https://github.com/prapaa-ai/agav/pull/348) · [#346](https://github.com/prapaa-ai/agav/pull/346) |

</details>

## Projects

### HimRide &nbsp; <sub>Project Lead &amp; Architect</sub>

`TypeScript` `NestJS` `PostgreSQL` `Redis` `React Native` `Expo`

I led development of HimRide, a mobility platform for Uttarakhand. I designed the backend for two mobile apps and an operations dashboard, and built the booking flow from seat reservation to driver payout.

- **Driver dispatch.** In the mountains, the closest driver on a map can be a long drive away. I used H3 and Redis `GEOSEARCH` to find candidates, then matched groups of riders and drivers with the Hungarian algorithm to reduce total pickup time.
- **Live tracking.** I connected the rider app, driver app and dashboard through Socket.IO and Redis Pub/Sub so all three show the same trip status and driver location.
- **Payments and settlements.** I built an append-only, double-entry ledger in PostgreSQL. Idempotency keys prevent duplicate payment orders after a network drop, and a consistent wallet locking order prevents circular waits.

### [NetPredict](https://github.com/The-AnkitPatel/NetPredict) &nbsp; <sub>Network forecasting</sub>

`Python` `FastAPI` `LightGBM` `TypeScript`

**How early can you spot a link about to drop packets?** NetPredict tracks queue depth, round-trip time and retransmissions to estimate congestion risk **5, 15 and 30 minutes** ahead. TreeSHAP shows which signals drove each forecast.

[Open the simulator](https://netpredict-cockpit.vercel.app/) &nbsp; · &nbsp; [Read the docs](https://netpredict-docs.vercel.app/docs) &nbsp; · &nbsp; [Source](https://github.com/The-AnkitPatel/NetPredict)

<details>
<summary>Dashboard preview &nbsp; · &nbsp; Try rerouting 20% of the traffic</summary>

<p><a href="https://netpredict-cockpit.vercel.app/"><img width="100%" src="https://raw.githubusercontent.com/The-AnkitPatel/NetPredict/main/docs/screenshots/dashboard_overview.png" alt="NetPredict dashboard with queue occupancy, round-trip time and packet loss" /></a></p>

Run a simulated incident, open the What-If Scenario Lab and divert 20% of the traffic. Compare the three forecast windows to see how quickly the queue recovers.

</details>

<table width="100%">
<tr>
<td valign="top" width="50%">
<h3><a href="https://leavedesk.nituk.ac.in/">LeaveDesk</a></h3>
<sub>CAMPUS INFRASTRUCTURE &nbsp; / &nbsp; NIT UTTARAKHAND</sub>
<p>Students request leave, faculty and wardens approve it, and staff scan a QR pass at the gate. PostgreSQL row locks keep simultaneous approvals from advancing a request twice.</p>
<code>TypeScript</code> <code>PostgreSQL</code> <code>React</code>
</td>
<td valign="top" width="50%">
<h3><a href="https://github.com/The-AnkitPatel/clipvault">ClipVault</a></h3>
<sub>WINDOWS &nbsp; / &nbsp; DESKTOP TOOLING</sub>
<p>Press <kbd>Win</kbd> + <kbd>V</kbd> to search clipboard history and paste several clips in order. Keeping the window warm brings it up in about <b>38 ms</b>. History stays encrypted on disk.</p>
<code>Python</code> <code>PyQt6</code> <code>AES-GCM</code>
</td>
</tr>
<tr>
<td valign="top" colspan="2">
<h3><a href="https://github.com/The-AnkitPatel/NexusOps">NexusOps</a></h3>
<sub>AI SYSTEMS &nbsp; / &nbsp; RETRIEVAL AND TRACING</sub>
<p>A single support question can involve both a ticket and a policy document. NexusOps routes it to SQL, document search or both, then traces tool calls and token use with OpenTelemetry.</p>
<code>FastAPI</code> <code>SQLite</code> <code>BM25</code>
</td>
</tr>
</table>

## Engineering toolkit

<p align="center">
  <img src="https://skillicons.dev/icons?i=go,ts,python,cpp,c,js,postgres,redis,prisma,fastapi,nestjs,nodejs,linux,docker,kubernetes,aws,gcp,nginx,grafana,githubactions,react,nextjs,tailwind,git&amp;perline=12&amp;theme=dark" alt="Go, TypeScript, Python, C++, C, JavaScript, PostgreSQL, Redis, Prisma, FastAPI, NestJS, Node.js, Linux, Docker, Kubernetes, AWS, Google Cloud, Nginx, Grafana, GitHub Actions, React, Next.js, Tailwind CSS and Git" width="600" />
</p>

<div align="center">
<table width="100%">
<thead>
<tr><th align="left" width="200">Area</th><th align="left" width="760">Tools and technologies</th></tr>
</thead>
<tbody>
<tr><td align="left" valign="top"><strong>Languages</strong></td><td align="left">Go, TypeScript, Python, C++, C, JavaScript, SQL, Bash</td></tr>
<tr><td align="left" valign="top"><strong>Backend &amp; APIs</strong></td><td align="left">NestJS, Node.js, Express, FastAPI, REST, gRPC, WebSockets, Socket.IO, SSE</td></tr>
<tr><td align="left" valign="top"><strong>Storage &amp; queues</strong></td><td align="left">PostgreSQL, Redis, SQLite, Prisma, BullMQ, Redis Streams, Pub/Sub</td></tr>
<tr><td align="left" valign="top"><strong>Observability</strong></td><td align="left">OpenTelemetry, OTLP, Prometheus, Grafana, Cloud Trace</td></tr>
<tr><td align="left" valign="top"><strong>Linux &amp; networks</strong></td><td align="left">Linux, TCP/IP, POSIX sockets, eBPF, systemd, GDB, strace</td></tr>
<tr><td align="left" valign="top"><strong>Infrastructure</strong></td><td align="left">AWS, Google Cloud, Docker, Docker Compose, Kubernetes, Helm, Terraform, Nginx</td></tr>
<tr><td align="left" valign="top"><strong>Interfaces</strong></td><td align="left">React, Next.js, React Native, Expo, Vite, Tailwind CSS, PyQt6, Streamlit</td></tr>
<tr><td align="left" valign="top"><strong>Dev tools &amp; CI</strong></td><td align="left">Git, GitHub Actions, Turborepo, Go testing, pytest, Jest, Playwright</td></tr>
<tr><td align="left" valign="top"><strong>ML &amp; forecasting</strong></td><td align="left">LightGBM, scikit-learn, PyTorch, NumPy, pandas, TreeSHAP, conformal prediction</td></tr>
<tr><td align="left" valign="top"><strong>AI &amp; retrieval</strong></td><td align="left">Gemini, Vertex AI, RAG, BM25, embeddings, reciprocal rank fusion</td></tr>
</tbody>
</table>
</div>

## Education & credentials

**[NIT Uttarakhand](https://www.nituk.ac.in/)** &nbsp; · &nbsp; B.Tech in Computer Science and Engineering &nbsp; · &nbsp; Class of 2028

**[IIT Roorkee](https://github.com/The-AnkitPatel/Certificate/blob/main/IITR-Internship.pdf)** &nbsp; · &nbsp; Project intern, Department of Computer Science and Engineering &nbsp; · &nbsp; June–July 2026  
I built and evaluated predictive models under Dr. Pradumn K. Pandey.

[Harvard CS50’s Introduction to Programming with Python](https://cs50.harvard.edu/certificates/19ed713f-176d-4549-94ea-95e6044f8cdf) &nbsp; · &nbsp; [HackerRank SQL (Advanced)](https://www.hackerrank.com/certificates/1c05820ce918)

## GitHub activity

**1,767 contributions** in the 12 months ending 22 December 2026 &nbsp; · &nbsp; [Explore my pull requests](https://github.com/search?q=author%3AThe-AnkitPatel+is%3Apr&type=pullrequests)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/The-AnkitPatel/The-AnkitPatel/output/snake-dark.svg" />
  <img width="100%" alt="Animated contribution graph for The-AnkitPatel" src="https://raw.githubusercontent.com/The-AnkitPatel/The-AnkitPatel/output/snake.svg" />
</picture>

<p align="center">
  <a href="https://github.com/The-AnkitPatel?tab=repositories">Repositories</a> &nbsp; / &nbsp;
  <a href="https://github.com/search?q=author%3AThe-AnkitPatel+is%3Apr+is%3Amerged&amp;type=pullrequests">Merged pull requests</a> &nbsp; / &nbsp;
  <a href="https://ankitpatel-blog.vercel.app/">Writing</a> &nbsp; / &nbsp;
  <a href="mailto:ankitkumarpatel357@gmail.com">Get in touch</a>
</p>
