# CI/CD

> **Applies to**: InMemoryEmulator.Spanner v1.0.4+

## Overview

The project has three CI workflows that test against different Spanner backends:

| Workflow | Trigger | Backend | Filter |
|----------|---------|---------|--------|
| **CI** (`build.yml`) | Push / PR to `main` | In-memory + Go emulator | All tests (in-memory); `Target!=InMemoryOnly&Target!=GoEmulatorUnsupported` (emulator) |
| **Cloud Spanner** (`cloud-spanner-tests.yml`) | Weekly (Sunday 03:00 UTC) + manual | Real GCP Spanner | `Target!=InMemoryOnly` |

## CI Workflow (`build.yml`)

Runs automatically on every push and pull request to `main`. Four jobs:

1. **build** — Compiles the solution
2. **test-inmemory** — Unit tests + integration tests against the in-process emulator
3. **test-emulator** — Integration tests against the Go Spanner emulator (Docker service container)
4. **release** — Packs and pushes NuGet packages (only on `main` push)

No configuration required — this works out of the box.

## Cloud Spanner Workflow (`cloud-spanner-tests.yml`)

Runs integration tests against a real Google Cloud Spanner database. Triggers weekly and on manual dispatch (`workflow_dispatch`).

### How It Works

1. Authenticates to GCP using a service account key
2. Creates an ephemeral database named `test-{run_id}`
3. Runs all integration tests (except `InMemoryOnly`) against real Spanner
4. Drops the ephemeral database in a cleanup step (runs even if tests fail)

### One-Time GCP Setup

Run `scripts/setup-gcp-ci.sh` in [Google Cloud Shell](https://shell.cloud.google.com/) (or locally with `gcloud` CLI). The script:

1. Creates a GCP project (`spanner-emulator-ci`)
2. Links a billing account (required even for free tier)
3. Enables the Cloud Spanner API
4. Creates a free-tier Spanner instance in `europe-west2`
5. Creates a service account with `databaseAdmin` + `databaseUser` roles
6. Exports a JSON key

A PowerShell version is also available at `scripts/setup-gcp-ci.ps1`.

### Required GitHub Secrets / Variables

After running the setup script, configure these in **Settings → Secrets and variables → Actions**:

| Type | Name | Value |
|------|------|-------|
| **Secret** | `GCP_SA_KEY` | Full JSON key file contents |
| **Variable** | `GCP_PROJECT_ID` | GCP project ID (e.g. `spanner-emulator-ci`) |
| **Variable** | `SPANNER_INSTANCE_ID` | Spanner instance name (e.g. `ci-test-instance`) |

> The workflow checks `vars.GCP_PROJECT_ID` before running. If secrets are not configured, the workflow is silently skipped.

### Manual Trigger

Go to **Actions → Cloud Spanner Integration Tests → Run workflow** in the GitHub UI.

### Cost

The Spanner free tier provides 100 processing-unit-hours/month and 10GB storage at no cost. Weekly CI runs stay well within these limits.

## Test Targets

The `SPANNER_TEST_TARGET` environment variable controls which backend is used:

| Value | Backend | Used By |
|-------|---------|---------|
| `InMemory` (default) | In-process `FakeSpannerServer` | CI: `test-inmemory` job |
| `Emulator` | Docker Go Spanner emulator | CI: `test-emulator` job |
| `CloudSpanner` or `Cloud` | Real GCP Spanner instance | Cloud Spanner workflow |

### Test Traits

| Trait | Meaning | Included in Cloud Spanner? |
|-------|---------|---------------------------|
| _(none)_ | Runs on all backends | Yes |
| `InMemoryOnly` | Requires internal APIs | No |
| `GoEmulatorUnsupported` | Go emulator gaps | Yes |
| `GcpOnly` | Only on real Spanner | Yes |

### Running Locally

```powershell
# In-memory (default)
dotnet test

# Against Go emulator (requires Docker)
pwsh scripts/start-emulator.ps1
$env:SPANNER_TEST_TARGET = "Emulator"
dotnet test tests/InMemoryEmulator.Spanner.Tests.Integration --filter "Target!=InMemoryOnly&Target!=GoEmulatorUnsupported"

# Against real Cloud Spanner
$env:SPANNER_TEST_TARGET = "CloudSpanner"
$env:GCP_PROJECT_ID = "your-project"
$env:SPANNER_INSTANCE_ID = "your-instance"
$env:SPANNER_DATABASE_ID = "test-manual"
$env:GOOGLE_APPLICATION_CREDENTIALS = "path/to/sa-key.json"
dotnet test tests/InMemoryEmulator.Spanner.Tests.Integration --filter "Target!=InMemoryOnly"
```

## See Also

- [Unit Testing](Unit-Testing) — Test patterns and structure
- [Fault Injection](Fault-Injection) — Error simulation
- [Feature Matrix](Features) — What's supported
