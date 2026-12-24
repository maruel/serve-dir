# File index

Generated from first-line comments by `scripts/update_agents_file_index.py`. Do not edit below the heading.

- `.custom-gcl.yml`: Build the golangci-lint binary with the shared project linters.
- `.github/workflows/ci.yml`: CI checks for tests, coverage, static analysis, and generated files.
- `.github/workflows/release-start.yml`: Publish the Go module through the shared maruel/release workflow after push CI.
- `.golangci.yml`: Static analysis and formatting rules for the Go code.
- `AGENTS.md`: serve-dir
- `Makefile`: Repository development targets and pinned static analysis tools.
- `README.md`: Serves a directory over HTTP
- `RELEASE_NOTES.md`: Pending serve-dir release notes
- `loghttp/loghttp.go`: HTTP request logging middleware: status, size, duration, hijacked connections
- `loghttp/loghttp_test.go`: Example and tests for HTTP request logging and response forwarding.
- `main.go`: serve-dir serves a directory over HTTP and logs the request to stderr.
- `pyproject.toml`: Locked Python development tools and repository script checks.
- `scripts/AGENTS_INDEX.md`: Development scripts
