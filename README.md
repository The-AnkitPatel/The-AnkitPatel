# Ankit Kumar Patel

I work on Go backends and the traces they leave behind. I study computer science at [NIT Uttarakhand](https://www.nituk.ac.in/) (class of 2028).

[Portfolio](https://ankitkumarpatel.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/the-ankitkumarpatel/) · [Email](mailto:ankitkumarpatel357@gmail.com) · [LeetCode](https://leetcode.com/u/theankitpatel/) · [Hugging Face](https://huggingface.co/The-AnkitPatel)

## Merged upstream

**OpenTelemetry Go**  
A `304 Not Modified` from S3 can mean your cached copy is still valid. The AWS SDK instrumentation was flagging it as a failed request. I fixed how `otelaws` records `3xx` responses in [#10077](https://github.com/open-telemetry/opentelemetry-go-contrib/pull/10077).

- [#10096](https://github.com/open-telemetry/opentelemetry-go-contrib/pull/10096) · Added `RouteMiddleware` so traces and metrics keep the matched route when middleware copies the request.
- [#10076](https://github.com/open-telemetry/opentelemetry-go-contrib/pull/10076) · Made the OTLP exporter accept both missing and explicit `null` endpoints in JSON and YAML.

**Meshery**  
Fixed a socket leak in `mesheryctl` by closing HTTP response bodies across five CLI commands. [#22724](https://github.com/meshery/meshery/pull/22724)

## Selected projects

**[NetPredict](https://github.com/The-AnkitPatel/NetPredict)** · `Python` `FastAPI` `TypeScript`  
Forecasts network congestion 5, 15 and 30 minutes ahead. You can test how rerouting traffic changes the forecast in the [simulator](https://netpredict-cockpit.vercel.app/).

**[LeaveDesk](https://leavedesk.nituk.ac.in/)** · `PostgreSQL` `TypeScript`  
I built NIT Uttarakhand’s leave and gate pass system. Each approval locks the request row with `SELECT FOR UPDATE` so two reviewers can’t advance the same request twice.

**[ClipVault](https://github.com/The-AnkitPatel/clipvault)** · `Windows`  
Press `Win+V`, select several clips and paste them in order. Clipboard history stays encrypted on disk across reboots.
