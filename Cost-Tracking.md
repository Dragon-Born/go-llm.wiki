# Cost Tracking

Track and manage API costs per request and across your application.

## Per-Request Cost

Every response includes cost information:

```go
meta := ai.Claude().User("Hello").SendWithMeta()

fmt.Printf("Cost: %s\n", meta.CostString())       // "$0.0012"
fmt.Printf("Cost: $%.6f\n", meta.Cost())          // Precise value
fmt.Printf("Tokens: %d\n", meta.Tokens)
fmt.Printf("Prompt tokens: %d\n", meta.PromptTokens)
fmt.Printf("Completion tokens: %d\n", meta.CompletionTokens)
```

## Cost Calculation

```go
// Calculate cost for known token counts
cost := ai.CalculateCost(ai.ModelClaudeOpus, 1000, 500)
// 1000 input tokens + 500 output tokens

// Estimate before sending
estimatedCost := ai.EstimatePromptCost(ai.ModelClaude, len(myPrompt))
```

## Model Pricing

Current pricing (per 1M tokens):

```go
// Access pricing directly
pricing := ai.ModelPricingMap[ai.ModelClaudeOpus]
fmt.Printf("Input: $%.2f/1M\n", pricing.InputPerMillion)
fmt.Printf("Output: $%.2f/1M\n", pricing.OutputPerMillion)
```

| Model | Input/1M | Output/1M |
|-------|----------|-----------|
| Claude Opus | $15.00 | $75.00 |
| Claude Sonnet | $3.00 | $15.00 |
| Claude Haiku | $0.25 | $1.25 |
| GPT-5 | $5.00 | $15.00 |
| GPT-4o | $2.50 | $10.00 |
| GPT-4o Mini | $0.15 | $0.60 |
| Gemini Pro | $1.25 | $5.00 |
| Gemini Flash | $0.075 | $0.30 |

## Cost Tracker

Track accumulated costs:

```go
tracker := ai.NewCostTracker()

// After each request
meta := ai.Claude().User("Q1").SendWithMeta()
tracker.Track(meta)

meta = ai.GPT4o().User("Q2").SendWithMeta()
tracker.Track(meta)

// Get summary
fmt.Println(tracker.Summary())
// Cost Summary:
//   Total Cost:     $0.0045
//   Request Count:  2
//   Tokens Used:    1523
//   Avg Cost/Req:   $0.002250
// 
// Cost by Model:
//   - claude-opus: $0.0032
//   - gpt-4o: $0.0013
```

## Global Cost Tracking

Enable automatic tracking for all requests:

```go
ai.EnableCostTracking()

// Make requests...
ai.Claude().Ask("Question 1")
ai.GPT4o().Ask("Question 2")

// View costs
ai.PrintCostSummary()
fmt.Printf("Total: $%.4f\n", ai.TotalCost())
```

## Budget Controls

Set spending limits:

```go
budget := ai.WithBudget(0.10) // $0.10 limit

for _, prompt := range prompts {
    // Check before each request
    if err := budget.CheckBudget(); err != nil {
        fmt.Println("Budget exceeded!")
        break
    }
    
    meta := ai.Claude().User(prompt).SendWithMeta()
    budget.Track(meta)
    
    fmt.Printf("Remaining: %s\n", budget.RemainingString())
}
```

## Cost-Aware Model Selection

```go
// Find cheapest model from options
cheap := ai.CheapestModel(
    ai.ModelClaudeOpus, 
    ai.ModelClaudeSonnet, 
    ai.ModelClaudeHaiku,
)
// Returns ModelClaudeHaiku

// Find highest quality (most expensive)
best := ai.MostExpensiveModel(
    ai.ModelGPT4o, 
    ai.ModelGPT4oMini,
)
// Returns ModelGPT4o
```

## Embedding Costs

```go
resp, _ := ai.Embed("text").DoWithMeta()
cost := ai.CalculateEmbeddingCost(ai.EmbedTextSmall3, resp.TotalTokens)
```

## Audio Costs

```go
// TTS cost (per character)
cost := ai.CalculateTTSCost(ai.TTSTTS1, len(text))

// STT cost (per minute)
resp, _ := ai.Transcribe("audio.mp3").DoWithMeta()
cost := ai.CalculateSTTCost(ai.STTWhisper1, resp.Duration)
```

## Use Cases

### Cost Monitoring Dashboard

```go
tracker := ai.NewCostTracker()

// Wrap your AI calls
func TrackedAsk(model ai.Model, prompt string) (string, error) {
    meta := ai.New(model).User(prompt).SendWithMeta()
    tracker.Track(meta)
    return meta.Content, meta.Error
}

// Periodic reporting
go func() {
    for range time.Tick(time.Hour) {
        tracker.Print()
        tracker.Reset()
    }
}()
```

### Per-User Budgets

```go
type UserBudget struct {
    userID  string
    tracker *ai.BudgetTracker
}

userBudgets := make(map[string]*UserBudget)

func AskWithUserBudget(userID, prompt string) (string, error) {
    budget := userBudgets[userID]
    if budget == nil {
        budget = &UserBudget{
            userID:  userID,
            tracker: ai.WithBudget(1.00), // $1 per user
        }
        userBudgets[userID] = budget
    }
    
    if err := budget.tracker.CheckBudget(); err != nil {
        return "", fmt.Errorf("user %s: %w", userID, err)
    }
    
    meta := ai.Claude().User(prompt).SendWithMeta()
    budget.tracker.Track(meta)
    
    return meta.Content, meta.Error
}
```

### Cost Optimization

```go
// Use cheap model for simple tasks
simple := ai.CheapestModel(ai.ModelGPT4oMini, ai.ModelClaudeHaiku)

// Use expensive model for complex tasks
complex := ai.MostExpensiveModel(ai.ModelClaudeOpus, ai.ModelGPT5)

func SmartRoute(prompt string, isComplex bool) *ai.Builder {
    if isComplex {
        return ai.New(complex)
    }
    return ai.New(simple)
}
```

### Batch Cost Estimation

```go
prompts := []string{"p1", "p2", "p3"}

// Estimate total cost before running
totalChars := 0
for _, p := range prompts {
    totalChars += len(p)
}
estimated := ai.EstimatePromptCost(ai.ModelClaude, totalChars)
fmt.Printf("Estimated cost: $%.4f\n", estimated)

// Confirm before proceeding
if estimated > 1.00 {
    fmt.Println("Warning: batch will cost over $1")
}
```

## Custom Pricing

Update pricing for new models or corrections:

```go
ai.ModelPricingMap[ai.Model("custom-model")] = ai.ModelPricing{
    InputPerMillion:  2.00,
    OutputPerMillion: 8.00,
}
```

