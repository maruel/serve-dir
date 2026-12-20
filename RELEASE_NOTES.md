# Pending serve-dir release notes

- Building now requires Go 1.27.5 or later.
- `loghttp.Handler` exposes `http.Hijacker` only when the underlying
  `http.ResponseWriter` supports it. Hijacking an unsupported writer used to
  panic.
