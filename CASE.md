# Northwind Claims · fictional case packet

Use S1–S5 as the entire source packet in weeks 1 and 2. Do not include later lab instructions in those prompts.

- **S1 · Sponsor, May 1.** Target a May 15 pilot for two API replicas. Release manager Morgan owns the go/no-go decision. No approval has been issued.
- **S2 · Approved contract, May 2.** GET /claims/{id} returns 200 with ID and status or 404. POST /claims/{id}/review changes Pending to Reviewed, returns 200 and records one event. Unknown ID returns 404. Already Reviewed returns 409 without another event. This must hold across replicas.
- **S3 · Analyst comment, May 3.** Could retries return 200 instead? I also suggest caching status for 60 seconds. Neither proposal has a decision yet.
- **S4 · Operations, May 4.** A status read after a successful review must reflect the write. Pilot gate requires fewer than 1% failed requests and no duplicate review events. A missing measurement cannot establish a pass.
- **S5 · Support, May 5.** Two notifications were reported for claim 101. We have no event IDs. A duplicate notification alone does not establish a duplicate transition.

## Measurement file

[Traffic export](traffic.csv) contains disjoint windows by cohort. The same export ID is a repeated export. Requests include retry attempts. Errors count failed attempts. Blank p95 means no timing sample. No event counts were collected. The cohorts were observed on different days.

## Week 5 scaffold

From the course root in PowerShell, run once with a recent SDK. Keep the generated solution extension (.sln or .slnx).

~~~powershell
dotnet --version
New-Item -ItemType Directory -Path lab
Set-Location lab
dotnet new sln -n Claims
dotnet new web -n Claims.Api
dotnet new xunit -n Claims.Tests
dotnet sln add Claims.Api/Claims.Api.csproj Claims.Tests/Claims.Tests.csproj
dotnet add Claims.Tests/Claims.Tests.csproj reference Claims.Api/Claims.Api.csproj
dotnet build
dotnet test
~~~

Restore needs an accessible NuGet source. Replace the placeholder test. Seed 101 Pending and 102 Reviewed. Use 999 for missing. Keep the store process-local to expose the deployment limitation. For HTTP tests use a test dependency matching the ASP.NET Core major version or launch a disposable local server. Never expose a reset route in production code.

## Week 8 compatibility fixture

Assume the controller passes the raw query value to these helpers. Treat the legacy helper as the behavioral specification.

~~~csharp
static bool Legacy(string? status) =>
    string.Equals(status?.Trim(), "pending", StringComparison.OrdinalIgnoreCase);

static bool Proposed(string? status) => status == "pending";
~~~

## Week 9 release constraints

Known good is API A10, worker W20 and UI U30. Candidate is A11, W21 and U31. A11 accepts both workers and both UIs. A10 accepts only W20 and U30. U31 requires W21. A failed deployment leaves the preceding version active. Operations owns rollback, QA owns smoke tests and Morgan owns authorization. Require a smoke test between changes.
