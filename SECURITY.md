# Security policy

installer.dev generates install scripts that people pipe into a shell on their own machines. A flaw in those scripts or in the service that serves them can reach every machine that runs one, so reports get handled before anything else.

## Report a vulnerability

Report it privately through [GitHub's vulnerability reporting](https://github.com/installer/installer/security/advisories/new). Don't open a public issue, discussion or pull request for it.

Include what you can of:

- the script URL or API endpoint involved
- the OS, the shell or PowerShell version, and the exact command you ran
- what an attacker could do, and what they need to be in a position to do it
- a proof of concept, or the steps to reproduce

You get a first answer within 7 days. I fix confirmed issues as fast as their severity calls for, then publish an advisory and credit you, unless you'd rather stay anonymous.

## What counts

In scope:

- the generated install, update, uninstall and remove scripts, for Unix and for Windows
- the service at `installer.dev`, `instl.sh` and their script subdomains
- the API under `/api/`, the badges, and the website
- the code in this organization's repositories

Out of scope:

- vulnerabilities in a program someone installs through installer.dev. Report those to that program's maintainers.
- a malicious release whose checksum matches. The script verifies that you got the file the maintainers uploaded, not that the file is safe. [Security](https://installer.dev/docs/security) covers what the verification guarantees and what it does not.
- rate limits, missing security headers on static pages, and other findings without a concrete way to harm a user

## Supported versions

installer.dev builds every script on request from the `main` branch, so there are no old versions to support. Only the live service and the current `main` count. A script that someone saved and serves from their own repository is theirs to update; [Host the script yourself](https://installer.dev/docs/self-hosting) explains how to keep it current.

## Testing

Test against a local copy: clone [installer/installer](https://github.com/installer/installer) and run `task dev`. Don't load test the production service, don't try to exhaust its rate limits, and don't access data that isn't yours.
