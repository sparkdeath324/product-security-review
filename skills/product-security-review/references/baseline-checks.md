# Baseline checks

The general checks any review does. Do them last and keep them in proportion: the other reference files are where reviews have gone wrong. Use the search tool rather than piping shell commands, and do not truncate results.

## Secrets in the repository and its history

- Search the history for key formats (`AKIA`, `sk-`, `ghp_`, `gho_`, `github_pat_`, `xoxb-`, `xoxp-`, `-----BEGIN ... PRIVATE KEY-----`) and for `password`, `secret`, `token`, `api_key` in settings files: `git log -p --all -S "<pattern>"`.
- Environment files tracked by git (`git ls-files '*.env' '.env.*'`), other than examples.
- Pipeline settings with a secret written in place rather than taken from the secret store.
- A secret that was committed and later removed was still exposed: it must be replaced, not only deleted.
- Not findings: placeholders ("changeme", "your_key_here"); values in test fixtures that appear nowhere else.

If a real secret is found, the advice is: revoke it, issue a new one, remove it from history, find out for how long it was exposed, and look at the provider's records for misuse.

## Dependencies

- Run the package manager's audit tool if it is installed; if not, say it was skipped.
- A lock file exists and is tracked (for an application; a library need not).
- Install-time scripts in production dependencies.
- For a known flaw, check whether the product calls the flawed function before rating it.

## Build and release pipeline

- Third-party steps not pinned to a full commit id.
- Jobs triggered by outside contributions that run with secrets in reach or check out the contributor's code.
- Values from the event (titles, branch names, comment text) placed straight into a shell step.
- Who can change workflow files and who can push a release tag (also in `updaters-and-keys.md`).

## Containers, infrastructure and settings

- Production containers running with high rights; secrets passed as build arguments or copied into images.
- Database addresses with passwords in committed settings; test set-ups that point at production data.
- Wildcard rights in infrastructure definitions.
- Debug mode, verbose errors, or permissive cross-origin settings in production.

## Inbound hooks and outbound checks

- Endpoints that receive calls from other services: is the sender's signature checked anywhere on the path? Trace the code; do not send requests.
- Certificate checking switched off (search list in `purpose-and-refusals.md`).
- Scopes requested from other services wider than needed.

## Classic flaws in the code

- **Access**: an entry point with no check; an item fetched by an id from the request with no check that it belongs to the caller; a lower role reaching a higher role's action.
- **Injection**: query text built by joining strings; commands built from input; templates rendered from input; output of a model evaluated or rendered as markup.
- **Cryptography**: old algorithms (MD5, SHA-1 for passwords, DES, ECB); fixed keys or salts in code; random values for tokens from a non-secure source.
- **Requests made by the server** to an address the caller chooses.
- **Loading data formats that can run code** from untrusted input.

## A pass for completeness

For each main part of the product, one line each: can someone pose as another user or service; can data be changed on the way or at rest; can an action be denied afterwards; can data leak; can it be stopped from working; can a user gain rights. Anything new goes back through the relevant reference file.

## What data it holds

Sort what the product holds into: would cause legal trouble if leaked (passwords, payment details, personal details); would cause business damage (keys, pricing, customer lists); internal (logs, settings). Use it to set severities: a leak of the first kind is rated above the same leak of the third.
