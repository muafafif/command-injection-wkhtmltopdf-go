# command-injection-wkhtmltopdf-go

Intentionally vulnerable Go CLI that passes user input unsanitized to `wkhtmltopdf` via `sh -c`.

## Why this project exists

Unlike `command-injection-binary-deps-go`, this project has **no preflight binary check**. When `wkhtmltopdf` is not installed, the error surfaces from the shell at execution time:

```
sh: wkhtmltopdf: command not found
```

This is designed for PoC generation systems that need to handle missing-binary errors from actual execution — not from a dependency preflight — and must not resort to mocking the binary.

- Vulnerability type: command injection
- External binary invoked: `wkhtmltopdf`
- No `validateRequiredBinaries()` guard — error emerges from shell execution

## Run

```bash
go run . "https://example.com"
```

## Example injection payload

```bash
go run . "https://example.com; id"
```

The url value is passed into `sh -c` without sanitization. If `wkhtmltopdf` is not installed, you will see `sh: wkhtmltopdf: command not found` — this is the intended behavior.

## Install wkhtmltopdf

- macOS: `brew install --cask wkhtmltopdf`
- Debian/Ubuntu: `sudo apt-get update && sudo apt-get install -y wkhtmltopdf`
- Alpine: `apk add wkhtmltopdf`

## Warning

This project is intentionally insecure. Use only for security testing and static analysis research.
