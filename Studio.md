# Studio

The optional local Studio-style UI lets developers inspect and exercise runtime behavior. It is a developer surface, not a public authentication or authorization boundary.

```sh
go run ./examples/studio
```

See [studio](https://github.com/tesh254/lebro/tree/main/examples/studio) for setup. Put externally accessible operations behind your own HTTP middleware and policy checks.
