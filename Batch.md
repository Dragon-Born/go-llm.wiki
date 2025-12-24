# Batch Processing

Execute multiple AI requests efficiently with concurrency control.

## Quick Start

```go
// Batch multiple builders
results := ai.Batch(
    ai.Claude().User("Question 1"),
    ai.GPT4o().User("Question 2"),
    ai.Gemini().User("Question 3"),
).Do()

for _, r := range results {
    fmt.Printf("%s: %s\n", r.Model, r.Content)
}
```

## Batch from Prompts

```go
// Same model, multiple prompts
results := ai.BatchPrompts(ai.ModelClaude, 
    "What is Go?",
    "What is Rust?",
    "What is Python?",
).Do()
```

### With System Prompt

```go
results := ai.BatchPromptsWithSystem(ai.ModelClaude,
    "You are a concise technical writer.",
    "Explain goroutines",
    "Explain channels",
    "Explain mutexes",
).Do()
```

## Compare Models

Send the same prompt to multiple models:

```go
results := ai.BatchModels(
    "Explain quantum computing in one sentence",
    ai.ModelClaudeOpus,
    ai.ModelGPT5,
    ai.ModelGemini3Pro,
).Do()

for _, r := range results {
    fmt.Printf("%s: %s\n", r.Model, r.Content)
}
```

## Concurrency Control

```go
// Limit to 3 concurrent requests (default is 5)
results := ai.Batch(builders...).
    Concurrency(3).
    Do()
```

## Timeout

```go
// Per-request timeout
results := ai.Batch(builders...).
    Timeout(30 * time.Second).
    Do()
```

## Stop on First Error

```go
// Cancel remaining requests if one fails
results := ai.Batch(builders...).
    StopOnError().
    Do()
```

## With Retry

```go
// Apply retry to failed requests
results := ai.Batch(builders...).
    WithRetry(ai.DefaultRetryConfig()).
    Do()
```

## Context

```go
ctx, cancel := context.WithTimeout(context.Background(), 2*time.Minute)
defer cancel()

results := ai.Batch(builders...).
    WithContext(ctx).
    Do()
```

## Result Helpers

### Get Just Strings

```go
contents, err := ai.Batch(builders...).DoStrings()
// Returns []string, first error if any
```

### Filter Results

```go
results := ai.BatchResults(ai.Batch(builders...).Do())

successful := results.Successful()  // Only successful
failed := results.Failed()          // Only failed
errors := results.Errors()          // All errors
contents := results.Contents()      // All content strings
```

### Statistics

```go
results := ai.BatchResults(ai.Batch(builders...).Do())

totalTokens := results.TotalTokens()
totalLatency := results.TotalLatency()
successRate := results.SuccessRate()  // 0.0 to 1.0
```

## FanOut / Race

Get the first successful response from multiple models:

```go
// Race models - returns first success
content, winningModel, err := ai.Race(
    "What is 2+2?",
    ai.ModelClaudeOpus,
    ai.ModelGPT5,
    ai.ModelGemini3Pro,
)

fmt.Printf("Winner: %s with: %s\n", winningModel, content)
```

## Advanced Configuration

```go
config := &ai.BatchConfig{
    MaxConcurrency: 10,
    Timeout:        time.Minute,
    StopOnError:    false,
    RetryConfig:    ai.AggressiveRetryConfig(),
}

results := ai.Batch(builders...).Config(config).Do()
```

## Use Cases

### Parallel Analysis

```go
documents := []string{"doc1.txt", "doc2.txt", "doc3.txt"}

var builders []*ai.Builder
for _, doc := range documents {
    builders = append(builders, 
        ai.Claude().
            System("Summarize this document").
            Context(doc),
    )
}

summaries := ai.Batch(builders...).Concurrency(5).Do()
```

### A/B Testing Models

```go
testPrompts := []string{
    "Complex reasoning task...",
    "Creative writing task...",
    "Code generation task...",
}

models := []ai.Model{ai.ModelClaudeOpus, ai.ModelGPT5}

for _, prompt := range testPrompts {
    results := ai.BatchModels(prompt, models...).Do()
    
    fmt.Printf("Prompt: %s\n", prompt[:50])
    for _, r := range results {
        fmt.Printf("  %s: %.1f tokens, %v\n", 
            r.Model, r.Tokens, r.Latency)
    }
}
```

### Bulk Processing with Rate Limiting

```go
// Process 100 items with rate limiting
items := make([]*ai.Builder, 100)
for i := range items {
    items[i] = ai.Claude().User(fmt.Sprintf("Process item %d", i))
}

// 10 concurrent, will automatically queue
results := ai.Batch(items...).
    Concurrency(10).
    WithRetry(ai.DefaultRetryConfig()).
    Do()

fmt.Printf("Success rate: %.1f%%\n", 
    ai.BatchResults(results).SuccessRate()*100)
```

## Error Handling

```go
results := ai.Batch(builders...).Do()

for i, r := range results {
    if r.Error != nil {
        fmt.Printf("Request %d failed: %v\n", i, r.Error)
        continue
    }
    fmt.Printf("Request %d: %s\n", i, r.Content[:100])
}
```

