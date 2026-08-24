# Operations and releases

- [Migrations](https://github.com/tesh254/lebro/blob/main/docs/migrations.md): storage and vector migration rules.
- [Wire format](https://github.com/tesh254/lebro/blob/main/docs/wire-format.md): HTTP/MCP compatibility and streams.
- [Releasing](https://github.com/tesh254/lebro/blob/main/docs/releasing.md): version and `pkg.go.dev` flow.
- [Stability](https://github.com/tesh254/lebro/blob/main/docs/stability.md): supported public surfaces.

Before release, run the full test suite, apply migrations in a controlled environment, evaluate representative behavior, and verify authorization, cancellation, and failure paths.
