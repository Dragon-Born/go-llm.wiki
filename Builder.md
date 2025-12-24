# Builder API

The Builder is the core of the ai package. It provides a fluent, chainable API for constructing and executing AI requests.

## Creating a Builder

```go
// From model shortcut
b := ai.GPT5()

// From model constant
b := ai.New(ai.ModelClaudeOpus)

// From string
b := ai.Use("openai/gpt-5.2")
```

## System Prompt

```go
// Inline
b.System("You are a helpful assistant")

// From file
b.SystemFile("prompts/analyst.md")

// From prompts/ directory (shortcut)
ai.Prompt("analyst")  // loads prompts/analyst.md
```

## Messages

```go
// Add user message
b.User("Hello!")

// Add assistant message (for context/examples)
b.Assistant("Hi there! How can I help?")

// Chain multiple
b.User("What is 2+2?").
  Assistant("4").
  User("And 3+3?")
```

## Template Variables

Replace `{{key}}` placeholders in system prompts:

```go
// Multiple variables
b.With(ai.Vars{
    "domain": "crypto",
    "style": "formal",
})

// Single variable
b.Var("domain", "stocks")
```

## Context Injection

Add file contents as context:

```go
// Single file
b.Context("main.go")

// Glob pattern
b.Context("src/*.go")

// Raw string
b.ContextString("data", "some raw content here")
```

## Execution

```go
// Basic send
content, err := b.Send()

// With metadata
meta := b.SendWithMeta()
fmt.Println(meta.Content)
fmt.Println(meta.Tokens)
fmt.Println(meta.Latency)

// Ask shorthand (adds user message + sends)
content, err := b.Ask("Hello!")

// JSON parsing
var result MyStruct
err := b.AskJSON("Return JSON...", &result)
```

## Streaming

```go
// Print as it arrives
b.Stream("Tell me a story")

// Custom callback
b.StreamResponse(func(chunk string) {
    // handle each chunk
})
```

## Retry & Fallback

```go
// Retry on failure
b.Retry(3)

// Fallback to other models
b.Fallback(ai.ModelClaudeOpus, ai.ModelGemini3Flash)

// Combined
b.Retry(2).Fallback(ai.ModelClaudeOpus).Ask("Hello")
```

## Request Options

### Temperature

Control randomness/creativity:

```go
resp, err := ai.GPT5().
    System("Be concise").
    Temperature(0.2).
    Ask("Summarize this article")
```

### Thinking (Reasoning Effort)

Controls “thinking”/reasoning effort for models that support it (sent as OpenRouter `reasoning`):

```go
resp, err := ai.Gemini().
    ThinkHigh().
    Ask("Solve this step-by-step")
```

## JSON Mode

```go
// Enable JSON mode (adds instruction to return JSON)
b.JSON()

// Parse into struct
var result struct {
    Name string `json:"name"`
    Age  int    `json:"age"`
}
err := b.AskJSON("Extract: John is 30", &result)
```

## Debug Mode

```go
// Per-request
b.Debug().Ask("Hello")

// Global
ai.Debug = true
```

## Cloning

```go
// Create a copy to reuse
base := ai.GPT5().System("You are helpful")
b1 := base.Clone().Ask("Hello")
b2 := base.Clone().Ask("Goodbye")
```

## Full Example

```go
meta := ai.Claude().
    SystemFile("prompts/analyst.md").
    With(ai.Vars{"domain": "AI"}).
    Context("market_data.json").
    Retry(3).
    Fallback(ai.ModelGPT5).
    Debug().
    User("Analyze current trends").
    SendWithMeta()

if meta.Error != nil {
    log.Fatal(meta.Error)
}

fmt.Printf("Response: %s\n", meta.Content)
fmt.Printf("Tokens: %d\n", meta.Tokens)
fmt.Printf("Latency: %v\n", meta.Latency)
```




