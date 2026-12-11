# Security Policy

## Reporting a vulnerability

Please report security issues privately via
[GitHub private vulnerability reporting](https://github.com/steiner-dominik/vmware-memory-report/security/advisories/new)
or by email to `contact@dominik.st`. Please do **not** open a public issue.

You can expect an initial response within a few days. Fixes ship as a new release
as soon as they are verified.

## Supported versions

Only the latest release is supported. Please update before reporting.

## Design notes

- No secrets are committed to this repository. vCenter credentials come from the
  Home Assistant options, environment variables or the scripts' own credential store.
- A read-only vCenter account is enough; the collector never changes anything.
- The Home Assistant app only accepts requests from the ingress proxy; the standalone
  web interface requires basic auth.
