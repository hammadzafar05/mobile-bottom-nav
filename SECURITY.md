# Security Policy

## Supported Versions

Security fixes are released for the current major version only.

| Version | Supported |
|---------|-----------|
| 1.x (`5.x` branch) | Yes |
| < 1.0 | No |

This plugin renders navigation markup; it does not handle authentication, uploads,
or MFA. Advisories in those areas belong to Filament and Laravel. The README lists
the patched Filament releases we recommend, and `composer audit` is the tool that
actually enforces that decision for your application.

## Reporting a Vulnerability

Please use GitHub's **private vulnerability reporting** on this repository's
Security tab. If that is not available, email hammadarain05@gmail.com instead of
opening a public GitHub issue.

Include as much detail as possible (steps to reproduce, affected version, potential
impact) to help triage the report quickly.

You can expect an initial response within a few days. Once a fix is confirmed, a new
release will be published and the issue will be disclosed responsibly.
