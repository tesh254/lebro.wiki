# Model providers

`lebro.Model` is provider-neutral: it exchanges canonical messages, tool calls, structured output, usage, finish reasons, and typed errors. Provider wire types remain in optional packages.

Available adapters include `github.com/tesh254/lebro/openai`, `anthropic`, and `gemini`.

```go
model, err := openai.New(openai.Config{APIKey: os.Getenv("OPENAI_API_KEY"), Model: "gpt-4o"})
if err != nil { panic(err) }
```

Use `errors.As` with `*lebro.ModelError`, or `errors.Is` with normalized sentinels such as `lebro.ErrModelRateLimited`.

Run [model-openai](https://github.com/tesh254/lebro/tree/main/examples/model-openai), [model-routing](https://github.com/tesh254/lebro/tree/main/examples/model-routing), or deterministic [model-fixtures](https://github.com/tesh254/lebro/tree/main/examples/model-fixtures).
