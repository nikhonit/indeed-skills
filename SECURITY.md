# Security policy

## Reporting a vulnerability

Email **nikhil@landkit.pro** with the subject line `SECURITY: indeed-skills`. Please do not open public issues for security reports.

We will acknowledge receipt within 72 hours and aim to publish a fix or mitigation within 14 days for confirmed issues.

## Dependency surface

The scripts in this repository use only the Python standard library:

- `urllib.request`, `urllib.parse`, `urllib.error` for HTTPS calls to `api.rolesapi.com`
- `json` for request/response serialization
- `os` for reading the `ROLESAPI_KEY` environment variable
- `argparse` for CLI parsing

There are no third-party packages, no transitive dependencies, and no build step. The only network destination is `https://api.rolesapi.com`.

## Credential handling

The scripts read the API key from the `ROLESAPI_KEY` environment variable at call time. They do not cache the key, write it to disk, or log it. API failures print a structured error message, never the key.

## Trademark

RolesAPI is an independent service and is not affiliated with, endorsed by, or sponsored by Indeed.
