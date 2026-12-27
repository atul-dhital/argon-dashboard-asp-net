# argon-dashboard-asp-net — maintenance and verification

## Audit scope

Snapshot reviewed on 2026-12-16 (master branch). This is a source and repository-structure review, not a production certification.

## Project entry points

- `CreativeTim.Argon.DotNetCore.Free.sln`
- `CreativeTim.Argon.DotNetCore.Free`
- `Dockerfile.postgresql-container`
- `LICENSE`
- `README.md`
- `docs`

## Open findings and next actions

Public fork with 2,716 paths matching generated/vendor directory names; preserve upstream license, compare fork delta, audit .NET dependencies rather than editing vendor assets. 2716 blob paths matched generated/vendor directory names; review after a clean build.

## Verification checklist

- [ ] Restore and build the solution with its declared .NET SDK/framework on an isolated development machine; test against a disposable database.
- [ ] Confirm relevant negative cases, permissions and failure recovery using a disposable environment; record commit SHA and logs.
- [ ] Review tracked sensitive data, credentials, and generated artifacts before distribution; retain original submission/backup evidence until the owner approves removal.
- [ ] Record release acceptance only after verification. No deployment, live changes, or release approval is implied by this document.

## Configuration boundary

The checked-in database connection examples contain local development defaults. Override the connection strings in private runtime configuration and never use template passwords for a reachable database. Verify Docker and local setup together before replacing template defaults.
