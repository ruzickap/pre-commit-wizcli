# Contributing

## Reporting Issues

Report bugs and feature requests via
[GitHub Issues](https://github.com/ruzickap/pre-commit-wizcli/issues).
Report vulnerabilities privately as described in [SECURITY.md](SECURITY.md).

## Pull Requests

- Use [Conventional Commits](https://www.conventionalcommits.org/) for
  commit messages and PR titles
- Run `pre-commit run --all-files` before pushing
- All CI checks (MegaLinter, tests, security scanners) must pass

## Test Policy

Every new hook or change in hook behavior must add or update a test in
the [`tests/`](tests/) directory (one directory per scenario with a
`run.sh` script). Run all tests with:

```bash
./tests/run-all-tests.sh
```
