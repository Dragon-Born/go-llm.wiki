# Tool/Function Calling

Enable AI models to call your Go functions for agentic workflows.

## Basic Usage

```go
// Define a tool with parameters
ai.GPT5().
    Tool("get_weather", "Get current weather for a city", ai.Params().
        String("city", "City name", true).
        Enum("unit", "Temperature unit", []string{"celsius", "fahrenheit"}, false).
        Build()).
    OnToolCall("get_weather", func(args map[string]any) (string, error) {
        city := args["city"].(string)
        return fmt.Sprintf(`{"temp": 22, "city": "%s"}`, city), nil
    }).
    User("What's the weather in Paris?").
    RunTools(5)
```

## Parameter Builder

The `Params()` builder makes schema creation easy:

```go
schema := ai.Params().
    String("name", "User's name", true).                    // required string
    Number("price", "Price in USD", true).                  // required number
    Int("quantity", "Item count", false).                   // optional integer
    Bool("active", "Is active", false).                     // optional boolean
    Enum("status", "Status", []string{"open", "closed"}, true). // required enum
    Array("tags", "Tags list", "string", false).            // optional string array
    Build()
```

## Using ToolDef

For cleaner code, define tools as structs:

```go
weatherTool := ai.ToolDef{
    Name:        "get_weather",
    Description: "Get weather for a location",
    Parameters: ai.Params().
        String("city", "City name", true).
        Build(),
    Handler: func(args map[string]any) (string, error) {
        city := args["city"].(string)
        // Call weather API...
        return `{"temp": 22, "conditions": "sunny"}`, nil
    },
}

searchTool := ai.ToolDef{
    Name:        "search_web",
    Description: "Search the web",
    Parameters: ai.Params().
        String("query", "Search query", true).
        Int("limit", "Max results", false).
        Build(),
    Handler: func(args map[string]any) (string, error) {
        query := args["query"].(string)
        // Perform search...
        return `[{"title": "Result 1", "url": "..."}]`, nil
    },
}

// Use multiple tools
ai.GPT5().
    ToolDef(weatherTool).
    ToolDef(searchTool).
    User("Search for weather APIs and tell me the current weather in NYC").
    RunTools(10)
```

## Manual Tool Handling

For more control, handle tool calls yourself:

```go
resp, err := ai.GPT5().
    Tool("calculate", "Perform math", ai.Params().
        String("expression", "Math expression", true).
        Build()).
    User("What is 15 * 23?").
    SendWithTools()

if resp.HasToolCalls() {
    for _, tc := range resp.ToolCalls {
        fmt.Printf("Model wants to call: %s with %s\n", 
            tc.Function.Name, tc.Function.Arguments)
        // Execute and continue conversation...
    }
}
```

## RunTools Loop

`RunTools(maxIterations)` automatically:

1. Sends the request
2. If model returns tool calls, executes them
3. Adds results to conversation
4. Repeats until model gives a final text response
5. Returns the final response

```go
result, err := ai.Claude().
    ToolDef(dbQueryTool).
    ToolDef(emailTool).
    User("Find all users who signed up this week and email them a welcome message").
    RunTools(20) // Max 20 tool iterations
```

## Tips

- **Return JSON** from handlers for structured data
- **Set reasonable iteration limits** to prevent infinite loops
- **Use Debug mode** to see tool calls: `ai.Debug = true`
- **Handle errors gracefully** in handlers - they become tool results

