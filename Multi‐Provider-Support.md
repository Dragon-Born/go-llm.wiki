# Multi-Provider Support

The `ai` package supports multiple AI providers out of the box. You can switch between providers seamlessly while keeping the same fluent API.

## Supported Providers

| Provider | Description | Env Variable |
|----------|-------------|--------------|
| **OpenRouter** | API gateway for all models (default) | `OPENROUTER_API_KEY` |
| **OpenAI** | Direct OpenAI API | `OPENAI_API_KEY` |
| **Anthropic** | Direct Anthropic API | `ANTHROPIC_API_KEY` |
| **Google** | Direct Google Gemini API | `GOOGLE_API_KEY` or `GEMINI_API_KEY` |
| **Ollama** | Local models | None (runs locally) |
| **Azure** | Azure OpenAI Service | `AZURE_OPENAI_API_KEY` |

## Quick Start

### Default Behavior (OpenRouter)

By default, all requests go through OpenRouter:

```go
// Uses OpenRouter (default provider)
ai.Claude().Ask("Hello")
ai.GPT5().Ask("Hello")
```

### Provider-First API

Use the provider-first pattern for explicit control:

```go
// Direct to Anthropic
ai.Anthropic().Claude().Ask("Hello")
ai.Anthropic().ClaudeSonnet().System("Be helpful").Ask("...")

// Direct to OpenAI
ai.OpenAI().GPT4o().Ask("Hello")
ai.OpenAI().GPT5().Temperature(0.7).Ask("...")

// Direct to Google Gemini
ai.Google().Gemini().Ask("Hello")
ai.Google().GeminiPro().ThinkHigh().Ask("Complex analysis...")

// Local Ollama
ai.Ollama().Use("llama3:8b").Ask("Hello")
ai.Ollama().Use("mistral").Temperature(0.7).Ask("...")

// Ollama on a different host
ai.OllamaAt("http://gpu-server:11434").Use("llama3:70b").Ask("...")

// Azure OpenAI
ai.Azure("https://mycompany.openai.azure.com").GPT4o().Ask("...")
```

## Environment Setup

Set the appropriate environment variable for each provider you want to use:

```bash
# OpenRouter (default)
export OPENROUTER_API_KEY="sk-or-..."

# Direct OpenAI
export OPENAI_API_KEY="sk-..."

# Direct Anthropic
export ANTHROPIC_API_KEY="sk-ant-..."

# Direct Google Gemini
export GOOGLE_API_KEY="..."  # or GEMINI_API_KEY

# Azure (optional, falls back to OPENAI_API_KEY)
export AZURE_OPENAI_API_KEY="..."

# Ollama requires no key (runs locally)
```

## Detailed Usage

### Anthropic Direct

```go
// Simple
resp, _ := ai.Anthropic().Claude().Ask("Hello")

// With options
resp, _ := ai.Anthropic().ClaudeSonnet().
    System("You are a helpful coding assistant").
    Temperature(0.3).
    ThinkHigh().  // Claude extended thinking
    Ask("Review this code")

// Available models
ai.Anthropic().Claude()       // Claude Opus 4.5
ai.Anthropic().ClaudeSonnet() // Claude Sonnet 4.5
ai.Anthropic().ClaudeHaiku()  // Claude Haiku 3.5
```

### OpenAI Direct

```go
// Simple
resp, _ := ai.OpenAI().GPT4o().Ask("Hello")

// With reasoning
resp, _ := ai.OpenAI().O1().
    ThinkHigh().  // o1 reasoning effort
    Ask("Solve this complex problem")

// Available models
ai.OpenAI().GPT5()      // GPT-5.2
ai.OpenAI().GPT5Codex() // GPT-5.2 Codex
ai.OpenAI().GPT4o()     // GPT-4o
ai.OpenAI().GPT4oMini() // GPT-4o Mini
ai.OpenAI().O1()        // o1 reasoning model
```

### Google Gemini Direct

```go
// Simple
resp, _ := ai.Google().Gemini().Ask("Hello")

// With thinking/reasoning
resp, _ := ai.Google().GeminiPro().
    ThinkHigh().  // Gemini thinking budget
    Ask("Analyze this complex problem")

// With PDF input
resp, _ := ai.Google().Gemini().
    PDF("document.pdf").
    Ask("Summarize this document")

// Available models
ai.Google().Gemini()       // Gemini Flash (fast, default)
ai.Google().GeminiPro()    // Gemini Pro (high precision)
ai.Google().GeminiFlash()  // Gemini Flash
ai.Google().Gemini2Pro()   // Gemini 2.0 Pro
ai.Google().Gemini2Flash() // Gemini 2.0 Flash
```

### Ollama (Local Models)

```go
// Use any locally installed model
resp, _ := ai.Ollama().Use("llama3:8b").Ask("Hello")
resp, _ := ai.Ollama().Use("mistral").Ask("Hello")
resp, _ := ai.Ollama().Use("codellama").Ask("Write a function")

// With vision (e.g., LLaVA)
resp, _ := ai.Ollama().Use("llava").
    Image("photo.png").
    Ask("What's in this image?")

// Custom Ollama host
resp, _ := ai.OllamaAt("http://192.168.1.100:11434").
    Use("llama3:70b").
    Ask("Hello")

// With options
resp, _ := ai.Ollama().Use("mistral").
    System("You are a helpful assistant").
    Temperature(0.7).
    JSON().  // Ollama supports JSON mode
    Ask("Return a JSON object with name and age")
```

### Azure OpenAI

```go
// Azure requires an endpoint
resp, _ := ai.Azure("https://mycompany.openai.azure.com").
    GPT4o().
    Ask("Hello")

// With deployment-specific endpoint
ai.Azure("https://mycompany.openai.azure.com/openai/deployments/gpt-4o").
    GPT4o().
    Ask("Hello")
```

## Creating Custom Clients

For production use, create explicit clients with custom configuration:

```go
import (
    "os"
    "time"
    ai "gopkg.in/dragon-born/go-llm.v1"
)

// Create configured clients
anthropic := ai.NewClient(ai.ProviderAnthropic, 
    ai.WithAPIKey(os.Getenv("ANTHROPIC_API_KEY")),
    ai.WithTimeout(60 * time.Second),
)

openai := ai.NewClient(ai.ProviderOpenAI,
    ai.WithAPIKey(os.Getenv("OPENAI_API_KEY")),
)

local := ai.NewClient(ai.ProviderOllama,
    ai.WithBaseURL("http://localhost:11434"),
)

// Use them
resp1, _ := anthropic.Claude().Ask("Hello from Anthropic")
resp2, _ := openai.GPT4o().Ask("Hello from OpenAI")
resp3, _ := local.Use("llama3:8b").Ask("Hello from local Ollama")
```

### Client Options

| Option | Description |
|--------|-------------|
| `WithAPIKey(key)` | Set API key |
| `WithBaseURL(url)` | Set custom base URL |
| `WithTimeout(duration)` | Set request timeout |
| `WithHeaders(map)` | Set custom headers |

## Changing Default Provider

Change the default provider for all package-level shortcuts:

```go
// Set Anthropic as default
ai.SetDefaultProvider(ai.ProviderAnthropic)

// Now all shortcuts use Anthropic directly
ai.Claude().Ask("Hello")  // Goes to Anthropic API
ai.ClaudeSonnet().Ask("Hello")  // Goes to Anthropic API

// Reset to OpenRouter
ai.SetDefaultProvider(ai.ProviderOpenRouter)
```

## Provider Switching on Builder

Switch provider mid-chain:

```go
// Start with model, switch provider
ai.Claude().
    Provider(ai.ProviderAnthropic).
    Ask("Hello")

// Or set a specific client
client := ai.NewClient(ai.ProviderOllama)
ai.New(ai.ModelLlama4).
    WithClient(client).
    Ask("Hello")
```

## Provider Types

Available provider constants:

```go
ai.ProviderOpenRouter  // Default
ai.ProviderOpenAI
ai.ProviderAnthropic
ai.ProviderGoogle
ai.ProviderOllama
ai.ProviderAzure
```

## Feature Support by Provider

| Feature | OpenRouter | OpenAI | Anthropic | Google | Ollama |
|---------|------------|--------|-----------|--------|--------|
| Streaming | ✅ | ✅ | ✅ | ✅ | ✅ |
| Tools | ✅ | ✅ | ✅ | ✅ | ⚡ (some) |
| Vision | ✅ | ✅ | ✅ | ✅ | ⚡ (LLaVA) |
| JSON Mode | ✅ | ✅ | ✅ | ✅ | ✅ |
| Thinking | ✅ | ✅ (o1) | ✅ | ✅ | ❌ |
| PDF Input | ❌ | ❌ | ✅ | ✅ | ❌ |

## Error Handling

Errors include provider context for easier debugging:

```go
resp, err := ai.Anthropic().Claude().Ask("Hello")
if err != nil {
    // Error format: "anthropic: [rate_limit] Rate limit exceeded"
    fmt.Println(err)
}
```

## Debug Mode

Enable debug to see provider activity:

```go
ai.Debug = true

ai.Anthropic().Claude().Ask("Hello")
// Output: → [anthropic] POST /messages
```

## Best Practices

1. **Use provider-first for clarity**: `ai.Anthropic().Claude()` is explicit about where requests go.

2. **Create clients for production**: Use `ai.NewClient()` with explicit configuration for production apps.

3. **Match model to provider**: Using `ai.Anthropic().GPT5()` will try to use GPT-5 through Anthropic (which won't work). Use appropriate models for each provider.

4. **Local dev with Ollama**: Use Ollama for local development to save API costs:
   ```go
   if os.Getenv("LOCAL_DEV") != "" {
       ai.SetDefaultClient(ai.NewClient(ai.ProviderOllama))
   }
   ```

5. **Fallback across providers**:
   ```go
   // Not yet implemented, but you can do:
   resp, err := ai.Ollama().Use("llama3:8b").Ask("Hello")
   if err != nil {
       resp, err = ai.OpenRouter().Claude().Ask("Hello")
   }
   ```

