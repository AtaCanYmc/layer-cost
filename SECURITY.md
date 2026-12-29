# Security policy

## Supported versions

Fixes are released for the latest version only. The hosted app always runs the current `main` branch, and installed copies update themselves the next time they are opened online.

## Report a vulnerability

Do not include vulnerability details in a public issue.

If the repository's [Security tab](https://github.com/AtaCanYmc/layer-cost/security) shows **Report a vulnerability**, use it to send a private report. Otherwise, open an issue that only asks the maintainer for a private contact channel.

Include the steps to reproduce, the browser and version, and the impact you expect. You should receive a reply within 48 hours.

## Scope

LayerCost is a static site with no server, accounts or credentials. Reports of particular interest include:

- Script injection through imported profile files or stored inputs.
- Problems with the service worker or cached content.
- Vulnerable dependencies that reach the production bundle.
- Weaknesses in the GitHub Actions workflows.
