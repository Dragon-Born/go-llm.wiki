# Smart Retry with Exponential Backoff

Robust retry handling with exponential backoff, jitter, and configurable error detection.

## Quick Start

```go
// Enable smart retry with 3 attempts
response, err := ai.Claude().
    RetryWithBackoff(3).
    Ask("Complex question...")
```

## How It Works

1. **Exponential Backoff**: Each retry waits longer than the last
2. **Jitter**: Random variation prevents thundering herd
3. **Smart Detection**: Only retries on transient errors (429, 500, 503, etc.)

Example timing with default config:
- Attempt 1: immediate
- Attempt 2: ~1s wait (1s × 2^0 ± jitter)
- Attempt 3: ~2s wait (1s × 2^1 ± jitter)
- Attempt 4: ~4s wait (1s × 2^2 ± jitter)

## Configuration

### Default Config

```go
config := ai.DefaultRetryConfig()
// MaxRetries:   3
// InitialDelay: 1s
// MaxDelay:     60s
// Multiplier:   2.0
// Jitter:       0.1 (10%)
```

### Custom Config

```go
config := ai.NewRetryConfig().
    WithMaxRetries(5).
    WithInitialDelay(500 * time.Millisecond).
    WithMaxDelay(30 * time.Second).
    WithMultiplier(1.5).
    WithJitter(0.2)

response, err := ai.Claude().
    RetryConfig(config).
    Ask("Question...")
```

### Presets

```go
// Aggressive: more retries, shorter delays
ai.Claude().RetryConfig(ai.AggressiveRetryConfig())

// Gentle: fewer retries, longer delays
ai.Claude().RetryConfig(ai.GentleRetryConfig())

// No retry
ai.Claude().NoRetry()
```

## What Gets Retried

By default, these are retried:

**HTTP Status Codes:**
- 429 Too Many Requests
- 500 Internal Server Error
- 502 Bad Gateway
- 503 Service Unavailable
- 504 Gateway Timeout

**Error Messages:**
- "connection reset"
- "connection refused"
- "timeout"
- "temporary failure"
- "rate limit"
- "overloaded"

### Custom Error Detection

```go
config := ai.NewRetryConfig().
    WithRetryOnStatus(408, 522).  // Add custom status codes
    WithRetryOnError("ECONNRESET", "socket hang up")

ai.Claude().RetryConfig(config).Ask("...")
```

## Generic Retry Function

Use the retry logic for any operation:

```go
result, err := ai.WithRetry(ctx, config, func() (string, error) {
    // Your operation here
    return doSomething()
})
```

## Jitter Explained

Jitter adds randomness to prevent the "thundering herd" problem when many clients retry simultaneously:

```go
// With 10% jitter (default):
// Base delay: 1000ms
// Actual delay: 900ms - 1100ms (random)

config := ai.NewRetryConfig().WithJitter(0.2) // 20% jitter
```

## Retry-After Header

The retry logic respects `Retry-After` headers from the server when present.

## Context Cancellation

Retries respect context cancellation:

```go
ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()

response, err := ai.Claude().
    WithContext(ctx).
    RetryWithBackoff(5).
    Ask("Question...")
```

## Debug Output

Enable debug mode to see retry attempts:

```go
ai.Debug = true

ai.Claude().RetryWithBackoff(3).Ask("Question...")
// Output:
// ↻ Retry 1/3 after 1.05s (error: rate limit exceeded)
// ↻ Retry 2/3 after 2.13s (error: rate limit exceeded)
// ✓ Success on attempt 3
```

## Best Practices

### For Rate Limits

```go
config := ai.NewRetryConfig().
    WithMaxRetries(5).
    WithInitialDelay(2 * time.Second).
    WithMultiplier(2.0)
```

### For Network Issues

```go
config := ai.NewRetryConfig().
    WithMaxRetries(3).
    WithInitialDelay(500 * time.Millisecond).
    WithRetryOnError("connection reset", "ETIMEDOUT")
```

### For High-Value Requests

```go
config := ai.NewRetryConfig().
    WithMaxRetries(10).
    WithMaxDelay(120 * time.Second).
    WithJitter(0.3)
```

## Combining with Fallbacks

```go
// Try Claude with retries, fall back to GPT if all fail
response, err := ai.Claude().
    RetryWithBackoff(3).
    Fallback(ai.ModelGPT4o).
    Ask("Question...")
```

