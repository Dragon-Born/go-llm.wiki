# Structured Output

Get guaranteed JSON responses that match your Go structs.

## Basic Usage

Define a struct and use `Into()`:

```go
type MovieReview struct {
    Title     string   `json:"title"`
    Rating    float64  `json:"rating"`
    Pros      []string `json:"pros"`
    Cons      []string `json:"cons"`
    Recommend bool     `json:"recommend"`
}

var review MovieReview
err := ai.Claude().Into("Review the movie Inception", &review)

fmt.Printf("Rating: %.1f/10\n", review.Rating)
fmt.Printf("Recommend: %v\n", review.Recommend)
```

## Type Support

The schema generator supports:

```go
type Example struct {
    // Primitives
    Name    string  `json:"name"`
    Age     int     `json:"age"`
    Score   float64 `json:"score"`
    Active  bool    `json:"active"`
    
    // Arrays
    Tags    []string `json:"tags"`
    Scores  []int    `json:"scores"`
    
    // Nested structs
    Address Address `json:"address"`
    
    // Optional fields (omitempty)
    Notes   string `json:"notes,omitempty"`
}

type Address struct {
    Street  string `json:"street"`
    City    string `json:"city"`
    Country string `json:"country"`
}
```

## Field Descriptions

Use the `desc` tag for better model understanding:

```go
type Analysis struct {
    Sentiment string  `json:"sentiment" desc:"positive, negative, or neutral"`
    Score     float64 `json:"score" desc:"confidence score from 0.0 to 1.0"`
    Keywords  []string `json:"keywords" desc:"top 5 relevant keywords"`
}
```

## Extracting from Responses

Parse existing responses:

```go
resp, _ := ai.GPT5().JSON().Ask("List 3 colors as JSON array")

colors, err := ai.ExtractJSON[[]string](resp)
// colors = ["red", "blue", "green"]
```

With generics:

```go
type Person struct {
    Name string `json:"name"`
    Age  int    `json:"age"`
}

person, err := ai.Parse[Person](response)
// or panic on error:
person := ai.MustParse[Person](response)
```

## Extracting Code Blocks

```go
resp, _ := ai.Claude().Ask("Write a Python hello world")

code := ai.ExtractCodeBlock(resp, "python")
// code = "print('Hello, World!')"

// Get all code blocks
blocks := ai.ExtractAllCodeBlocks(resp)
```

## With Other Features

Combine with system prompts, context, etc:

```go
type Report struct {
    Summary  string   `json:"summary"`
    Findings []string `json:"findings"`
    Risk     string   `json:"risk" desc:"low, medium, or high"`
}

var report Report
err := ai.Claude().
    System("You are a security analyst").
    Context("audit-log.txt").
    Temperature(0.2).
    Into("Analyze this audit log for security issues", &report)
```

## Tips

- Use `omitempty` for optional fields
- Add `desc` tags to guide the model
- Keep structs focused - don't ask for too much at once
- Lower temperature (0.2-0.5) improves consistency

