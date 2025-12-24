# Conversations

The `Chat()` method creates a conversation with memory - each message builds on previous context.

## Basic Usage

```go
chat := ai.GPT5().
    System("You are a helpful assistant").
    Chat()

// Each Say() adds to history and gets response
chat.Say("Hello!")
chat.Say("What did I just say?")  // It remembers!
chat.Say("Thanks!")
```

## Methods

### Say(message)

Send a message and get a response. Adds both to history.

```go
response, err := chat.Say("Hello!")
```

### History()

Get the full conversation history.

```go
messages := chat.History()
for _, m := range messages {
    fmt.Printf("[%s] %s\n", m.Role, m.Content)
}
```

### Dump()

Pretty-print the full conversation.

```go
chat.Dump()
// Output:
// ═══════════════════════════════════════════════════════════════
// 💬 Conversation History (openai/gpt-5.2)
// ═══════════════════════════════════════════════════════════════
// 
// [SYSTEM]
// You are a helpful assistant
// 
// [YOU]
// Hello!
// 
// [ASSISTANT]
// Hi there! How can I help you today?
// ...
```

### Clear()

Reset the conversation (keeps system prompt).

```go
chat.Clear()
```

### LastResponse()

Get the most recent assistant response.

```go
last := chat.LastResponse()
```

### Summarize()

Get a brief summary of the conversation stats.

```go
fmt.Println(chat.Summarize())
// Model: openai/gpt-5.2
// Messages: 6
// User: 3, Assistant: 3
```

## Full Example

```go
package main

import (
    ai "gopkg.in/dragon-born/go-llm.v1"
)

func main() {
    // Start conversation
    chat := ai.GPT5().
        System("You are a helpful assistant").
        Temperature(0.2).
        Chat()
    
    // Have a dialogue
    chat.Say("What is wisdom?")
    chat.Say("How do I find it?")
    chat.Say("Is ignorance bliss?")
    
    // Review the conversation
    chat.Dump()
    
    // Get stats
    ai.PrintStats()
}
```

## Tips

1. **Keep it focused** - Long conversations use more tokens
2. **Clear when done** - Reset for new topics
3. **Use system prompt** - Sets the tone for the whole chat
4. **Check history** - Debug what context the model sees




