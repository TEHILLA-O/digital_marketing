# Failure modes, fixes, and results

Honest engineering notes for this project. Nothing here is invented for polish.

## What can go wrong

- **Unauthenticated internal endpoints.** `/api/internal/*` between services has no authentication. Impact: anything on the network can call them. Fine for a local demo only.
- **Schema created on startup.** No EF migrations are committed, so a schema change on an existing database is not handled.
- **Vulnerable packages.** Some NuGet packages have published advisories (OpenTelemetry OTLP exporter 1.14.0, SSH.NET 2024.2.0) and should be updated.
- **Building the wrong solution file.** `LedgerX.sln` is empty; `LedgerX.slnx` is the one to use.
- **Expecting real banking.** There are no real payment rails, KYC, sanctions screening or FX.

## What went wrong

1. **The build failed on a clean clone.** `LedgerX.slnx` listed no projects, so restore, build and CI found nothing. CI had been red since September. Fixed on 1 November 2026 (`a19057a`).
2. **The Accounts API crashed on an empty database.** The seeder looked accounts up before saving them. Fixed on 1 November 2026 (`0fd6466`).
3. **The README had been blanked and the old one rendered as binary** because of a UTF-16 tail. It was restored, and the About text now describes LedgerX.

## Results

- 1 November 2026, after the fixes: build with 0 errors, Domain, Application and Architecture tests pass, integration tests pass in CI, 5 services healthy, and a demo £500 transfer completed with an idempotent replay and a balanced journal.
- No performance numbers have been measured.
