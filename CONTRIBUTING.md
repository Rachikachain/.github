# Contributing

Thanks for considering a contribution to RadhikaChain.

## Before you start

- Open an issue to discuss substantial changes before writing code.
- Never include secrets, API keys, private keys, database URLs or internal
  infrastructure details in issues, commits, tests or fixtures.
- All repositories are licensed under the Apache License 2.0. By contributing
  you agree your contribution is licensed under the same terms.

## Pull requests

1. Fork the repository and create a topic branch (`feat/...`, `fix/...`, `docs/...`).
2. Keep changes focused; avoid unrelated formatting churn.
3. Add or update tests when behavior changes.
4. Run the repository's CI command locally before pushing. For most repos this is
   `python -m compileall`/`pytest` (Python) or `cargo test --all` (Rust).
5. Make sure CI is green and complete the pull request template.
6. Squash-merge is the default merge method.

## Reporting bugs

Use the issue templates and include the affected repository, commit SHA,
expected vs. actual behavior, and a minimal reproduction. Remove sensitive
data from logs before posting.

## Security

Do not open public issues for vulnerabilities. Follow [SECURITY.md](SECURITY.md).
