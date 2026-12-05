# D365 Commerce — CSU API Tester (downloads)

A Windows desktop app for exploring, testing and load-testing the **Dynamics 365 Commerce Scale Unit (Retail Server) API**.
It ships with the full catalog of **653 endpoints** (CSU v9.58, platform 10.0.48), with their parameters, request-body schemas, responses and roles.

This repository only hosts the compiled app. **[Download the latest release](../../releases/latest)**.

## Run
1. Download `CsuApiTester-vX.Y.Z-win-x64.zip` from [Releases](../../releases) and extract it.
2. Run `CsuApiTester.exe` (keep it in the same folder as the other files).

**Requires:** [.NET 9 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/9.0) on Windows 10/11 or Windows Server.

## Features
| Tab | What it does |
|---|---|
| **API Explorer** | Search and filter by controller, type, method and role. A parameter grid builds the OData URL, sample JSON bodies come from the schema. Send, history, cURL export, extract values into variables, and assert on the response body. |
| **Collections / Scenarios** | Multi-step flows (e.g. create cart → add lines → checkout) where values from one step are passed to the next. |
| **Test all endpoints** | Runs a smoke test over any selection of endpoints in parallel and reports PASS / FAIL / SKIP, with CSV export. |
| **Load Test** | Virtual users, ramp-up, duration or fixed iterations, think time, a requests-per-second limit and an optional CSV data file. Live charts, p50/p90/p95/p99 per step, HTML and CSV reports. |
| **Environment & Auth** | Multiple environments. Anonymous, Bearer token, customer `id_token`, Entra ID client credentials or username/password. Secrets are encrypted with Windows DPAPI. |

## Notes
- Load tests create real traffic and data. Use sandbox / UAT / performance environments.
- Settings and collections are stored in `%AppData%\CsuApiTester\state.json`.
