# Model providers

`lebro.Model` is provider-neutral: it exchanges canonical messages, tool calls, structured output, usage, finish reasons, and typed errors. Provider wire types remain in optional packages.

Available adapters include `github.com/tesh254/lebro/openai`, `anthropic`, and `gemini`.

```go
model, err := openai.New(openai.Config{APIKey: os.Getenv("OPENAI_API_KEY"), Model: "gpt-4o"})
if err != nil { panic(err) }
```

## Capability matrix

| Adapter | Text | Tool calls | Streaming | Structured output |
|---|---|---|---|---|
| `openai` (chat-completions) | ✅ | ✅ function tools | ✅ text + tool calls | ✅ `response_format: json_schema` |
| `anthropic` (Messages API) | ✅ | ✅ `tool_use` blocks | ✅ text + tool calls | ✅ output schemas |
| `gemini` | ✅ | ✅ function calls | ✅ | ✅ JSON-schema subset |

All adapters clear the shared contract suite in `internal/testkit/contract.go`, including the "tool call" and "structured output" cases.

## OpenAI-compatible endpoints

The `openai` package works against any OpenAI-compatible chat-completions endpoint (`BaseURL`), including proxies and OpenRouter:

```go
model, err := openai.New(openai.Config{
	BaseURL: "https://openrouter.ai/api/v1",
	APIKey:  os.Getenv("OPENROUTER_API_KEY"),
	Model:   "vendor/model-name",
})
```

What it maps onto the wire:

- **Tools** — `ModelRequest.Tools` become function tools; a definition without an input schema defaults to a schemaless object parameter.
- **Tool-call history** — assistant turns carrying `ToolCalls` serialize as `content: null` plus `tool_calls`; tool results map by `tool_call_id`.
- **Structured output** — `ModelRequest.OutputSchema` becomes `response_format: {"type":"json_schema"}` with `name`, `strict`, and `schema`. Responses are accepted in the standard shape (JSON inside a string `content`) or as a bare JSON value; either way lebro validates the value locally against the requested schema.
- **Streaming** — streamed tool calls arrive as fragments that accumulate by index; complete calls are emitted as `ToolCall` deltas ahead of the terminal delta, and structured output attaches to the terminal delta when the accumulated text is valid JSON.

Two caveats worth knowing:

1. Provider-side restrictions stay enforced by the endpoint. A model without `json_schema` support (or a schema violating strict mode) surfaces as a normalized `*lebro.ModelError`; lebro still validates locally what does come back.
2. Request-body keys derived from the neutral protocol (`model`, `messages`, `stream`, `tools`, `response_format`) are owned by the mapping. Opaque `ModelRequest.Extension` fields merge into the body for everything else (`temperature`, `max_tokens`, `seed`, `tool_choice`, ...).

Use `errors.As` with `*lebro.ModelError`, or `errors.Is` with normalized sentinels such as `lebro.ErrModelRateLimited`.

Run [model-openai](https://github.com/tesh254/lebro/tree/main/examples/model-openai), [model-routing](https://github.com/tesh254/lebro/tree/main/examples/model-routing), or deterministic [model-fixtures](https://github.com/tesh254/lebro/tree/main/examples/model-fixtures).
