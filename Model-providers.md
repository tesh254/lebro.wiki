# Model providers

`lebro.Model` is provider-neutral: it exchanges canonical messages, tool calls, structured output, usage, finish reasons, and typed errors. Provider wire types remain in optional packages.

Available adapters include `github.com/tesh254/lebro/openai`, `anthropic`, and `gemini`.

```go
model, err := openai.New(openai.Config{APIKey: os.Getenv("OPENAI_API_KEY"), Model: "gpt-4o"})
if err != nil { panic(err) }
```

## Capability matrix

| Adapter | Text | Tool calls | Streaming | Structured output | Reasoning | Multipart input |
|---|---|---|---|---|---|---|
| `openai` (chat-completions) | ✅ | ✅ function tools | ✅ text + tool calls | ✅ `response_format: json_schema` | ✅ effort tiers, reasoning details, token usage | ✅ text + image + native PDF |
| `anthropic` (Messages API) | ✅ | ✅ `tool_use` blocks | ✅ text + tool calls | ✅ output schemas | ✅ extended-thinking budgets, signed thinking blocks | ✅ text + image + native PDF |
| `gemini` | ✅ | ✅ function calls | ✅ | ✅ JSON-schema subset | ✅ 2.5 budgets / newer thinking levels | ✅ text + image + native PDF |

All adapters clear the shared contract suite in `internal/testkit/contract.go`, including the "tool call", "structured output", and "reasoning" cases.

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
2. Request-body keys derived from the neutral protocol (`model`, `messages`, `stream`, `tools`, `response_format`, `reasoning`, `include_reasoning`) are owned by the mapping. Opaque `ModelRequest.Extension` fields merge into the body for everything else (`temperature`, `max_tokens`, `seed`, `tool_choice`, ...).

## Message content parts and attachments

A user `Message` can carry ordered **content parts** instead of a single content string. Parts are provider-neutral — text, image, and document (`application/pdf`) — and every adapter maps them to its provider's native input while preserving order. When `ContentParts` is set, `Content` must stay empty, and only user messages may carry parts (`Message.Validate` enforces both). Binary parts carry a MIME type and base64-encoded bytes; document parts also carry a filename and currently support PDF only.

```go
image, err := lebro.NewImagePart("image/png", base64.StdEncoding.EncodeToString(pngBytes))
if err != nil { panic(err) }

pdf, err := lebro.NewDocumentPart("report.pdf", lebro.DocumentMimeTypePDF, base64.StdEncoding.EncodeToString(pdfBytes))
if err != nil { panic(err) }

parts, err := lebro.NewMessageContentParts(
	lebro.MessageContentPart{Type: lebro.ContentPartText, Text: "What does this chart show?"},
	image,
	pdf,
)
if err != nil { panic(err) }

result, err := agent.Run(ctx, lebro.RunInput{
	ThreadID: "attachments-42",
	Messages: []lebro.Message{{Role: lebro.RoleUser, ContentParts: parts}},
})
```

Text file attachments are ordinary text parts wrapped in an XML attachment element that marks the span as user-provided attachment data — it does not grant the contents instruction priority. The helper accepts already-decoded UTF-8 text (file reading and character-encoding conversion stay with the caller) and rejects input XML cannot represent instead of silently corrupting it:

```go
attachment, err := lebro.NewTextAttachmentPart("notes.md", "text/markdown", notesUTF8Text)
if err != nil { panic(err) }
// attachment.Text == "<attachment filename=\"notes.md\" media_type=\"text/markdown\">\n...contents...</attachment>"
```

| Adapter | Text | Image | PDF |
|---|---|---|---|
| `openai` | `text` block | `image_url` with a `data:` URL | native `file` block with filename and base64 file data |
| `anthropic` | `text` block | base64 `image` source (`image/jpeg`, `image/png`, `image/gif`, `image/webp` — validated locally) | base64 `document` source; filename becomes the block title |
| `gemini` / `vertexai` | text part | `inlineData` blob | `inlineData` blob with `application/pdf` (no filename field on the wire) |

Semantics worth knowing:

- Adapters never drop a part, replace an image or PDF with a placeholder or extracted text, or switch endpoints. A part the endpoint cannot represent fails the request with a normalized `*lebro.ModelError` naming the part.
- `ContentParts` uses the same opaque, comparable encoding as `ModelToolCalls`, so `Message` stays comparable and map-key friendly.
- Transcripts persist every part, payload, and ordering byte-faithfully in the existing `messages.message` JSON column — no SQL migration. Older text-only records decode with zero parts and replay unchanged; a stored `content_parts` value that no longer validates fails loudly at decode rather than silently dropping parts.
- Generated responses stay text, tool calls, and structured JSON; image/PDF output is out of scope. The legacy text-only wire path is byte-identical to previous releases.

## Reasoning and thinking

`ReasoningConfig` is a provider-neutral per-request control. Set an effort tier — `off`, `minimal`, `low`, `medium`, `high`, `xhigh`, or `max` — or an exact `BudgetTokens` for providers that support token ceilings; the two are mutually exclusive. Adapters reject a tier they cannot represent instead of silently lowering it.

```go
result, err := agent.Run(ctx, lebro.RunInput{
	ThreadID: "architecture-review-42",
	Messages: []lebro.Message{{Role: lebro.RoleUser, Content: "Review this migration plan."}},
	Reasoning: lebro.ReasoningConfig{Effort: lebro.ReasoningHigh},
})
reply := result.Messages[len(result.Messages)-1]
fmt.Println(reply.Reasoning.Text) // displayable provider reasoning
```

| Adapter | Request mapping | Returned state |
|---|---|---|
| `openai` | `reasoning.effort` / `reasoning.max_tokens`; OpenRouter also gets `include_reasoning` | reasoning text, `reasoning_details`, `reasoning_tokens` |
| `anthropic` | extended-thinking budget: low/minimal 1024, medium ½ `MaxTokens`, high ¾, xhigh/max `MaxTokens-1` | thinking text, signed/redacted blocks, thinking tokens |
| `gemini` | 2.5 budgets (1024/4096/8192); newer models use thinking levels | thought text/signatures, thought-token count |

Reasoning semantics:

- Reasoning text streams on `StreamDelta.Reasoning` in arrival order and is preserved on the final assistant `Message.Reasoning`.
- `Message.Reasoning.Details` is opaque provider replay state (Anthropic signatures, Gemini thought signatures, OpenRouter `reasoning_details`). Lebro persists it in the transcript unchanged and returns it to the matching adapter on later turns; applications must not parse, edit, log, or render it.
- Only assistant messages may carry reasoning; `Message.Validate` enforces this. Existing Memory, SQLite, and Postgres records are forward-compatible — no SQL migration.
- HTTP and AI SDK transport expose displayable reasoning only when the configured redactor permits it (the default redactor suppresses it); opaque replay details are never sent over either transport.

Run [reasoning](https://github.com/tesh254/lebro/tree/main/examples/reasoning) for an OpenRouter-backed streamed review with a durable thread (requires `OPENROUTER_API_KEY` and `OPENROUTER_MODEL`).

Use `errors.As` with `*lebro.ModelError`, or `errors.Is` with normalized sentinels such as `lebro.ErrModelRateLimited`.

Run [model-openai](https://github.com/tesh254/lebro/tree/main/examples/model-openai), [model-routing](https://github.com/tesh254/lebro/tree/main/examples/model-routing), or deterministic [model-fixtures](https://github.com/tesh254/lebro/tree/main/examples/model-fixtures).
