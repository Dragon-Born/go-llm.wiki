# AI Package Documentation

A developer-friendly Go package for AI models with multi-provider support.

## Table of Contents

- [Quick Start](./quick-start.md)
- [**Multi-Provider Support**](./providers.md) ⚡ NEW
- [Models](./models.md)
- [Builder API](./builder.md)
- [Prompts](./prompts.md)
- [Streaming](./streaming.md)
- [Conversations](./conversations.md)
- [Comparing Models](./comparing.md)
- [Tool Calling](./tools.md)
- [Vision/Images](./vision.md)
- [Structured Output](./schema.md)
- [Advanced Features](./advanced.md)
- [Configuration](./configuration.md)

## Overview

The `ai` package provides a fluent, chainable API for interacting with AI models. It supports **multiple providers** (OpenRouter, OpenAI, Anthropic, Ollama, Azure) and is designed for rapid experimentation and testing of prompts.

```go
import ai "gopkg.in/dragon-born/go-llm.v1"

// Quick one-liner (uses OpenRouter by default)
ai.Ask("Hello!")

// Fluent API
ai.GPT5().
    System("You are helpful").
    User("Explain AI").
    Send()

// Direct provider access
ai.Anthropic().Claude().Ask("Hello")      // Direct to Anthropic
ai.OpenAI().GPT4o().Ask("Hello")          // Direct to OpenAI  
ai.Ollama().Use("llama3:8b").Ask("Hello") // Local Ollama

// With all the bells and whistles
ai.Claude().
    SystemFile("prompts/analyst.md").
    With(ai.Vars{"domain": "crypto"}).
    Context("data.json").
    Retry(3).
    Fallback(ai.ModelGemini3Flash).
    Ask("Analyze this")
```

## Package Structure

```
ai/
├── ai.go                   # Shortcuts, settings, model helpers
├── builder.go              # Fluent Builder API
├── client.go               # Multi-provider client
├── provider.go             # Provider interface & types
├── provider_openrouter.go  # OpenRouter provider
├── provider_openai.go      # OpenAI provider
├── provider_anthropic.go   # Anthropic provider
├── provider_ollama.go      # Ollama provider (local)
├── providers.go            # Provider shortcuts (Anthropic(), etc.)
├── types.go                # Shared types
├── chat.go                 # Conversation helper
├── compare.go              # Multi-model comparison
├── models.go               # Model constants
├── prompts.go              # Prompt file loading
├── cache.go                # Response caching
├── stats.go                # Token/cost tracking
├── stream.go               # Streaming support
├── tools.go                # Function/tool calling
├── schema.go               # Structured output
├── vision.go               # Image support
└── pretty.go               # Colored output
```

## Core Concepts

### Builder Pattern
Every request starts with a Builder that you chain methods on:

```go
ai.GPT5()           // returns *Builder
    .System("...")  // returns *Builder
    .User("...")    // returns *Builder
    .Send()         // executes, returns (string, error)
```

### Model Shortcuts
Convenient functions that return a Builder for each model:

```go
ai.GPT5()        // OpenAI GPT-5.2
ai.Claude()      // Anthropic Claude Opus 4.5
ai.Gemini()      // Google Gemini 3 Flash
ai.Grok()        // xAI Grok 3
ai.Use("any/id") // Any OpenRouter model
```

### Global Settings

```go
ai.Debug = true   // Print requests/responses
ai.Pretty = true  // Colored output (default)
ai.Cache = true   // Cache identical requests
```




