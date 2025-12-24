# Prompts

The ai package provides utilities for managing system prompts stored as files.

## Directory Structure

```
prompts/
├── analyst.md
├── coder.md
├── creative.md
└── socrates.md
```

## Configuration

```go
// Default directory
ai.PromptsDir = "prompts"

// Change if needed
ai.PromptsDir = "my-prompts"
```

## Loading Prompts

### Via Builder

```go
// Load by path
ai.GPT5().SystemFile("prompts/analyst.md")

// Or any path
ai.GPT5().SystemFile("/absolute/path/to/prompt.md")
```

### Via Prompt Shortcut

```go
// Loads prompts/analyst.md, returns Builder with GPT-5
ai.Prompt("analyst").Ask("Question")

// With variables
ai.PromptWith("analyst", ai.Vars{"domain": "crypto"}).Ask("Question")
```

### Direct Loading

```go
// Get raw content
content, err := ai.LoadPrompt("analyst")

// Panic on error
content := ai.MustLoadPrompt("analyst")

// Use with any model
ai.Claude().System(content).Ask("Question")
```

## Template Variables

Prompts can contain `{{variable}}` placeholders:

```markdown
# Market Analyst

You are an expert in {{domain}} markets.
Your style is {{style}}.
```

Apply variables:

```go
// Via With()
ai.Prompt("analyst").
    With(ai.Vars{"domain": "crypto", "style": "formal"}).
    Ask("Update?")

// Via Var()
ai.Prompt("analyst").
    Var("domain", "stocks").
    Var("style", "casual").
    Ask("Update?")

// Via PromptWith
ai.PromptWith("analyst", ai.Vars{"domain": "crypto"}).Ask("Update?")

// Manual
content := ai.MustLoadPrompt("analyst")
content = ai.ApplyVars(content, ai.Vars{"domain": "crypto"})
```

## Listing Prompts

```go
// Get all available prompt names
names, err := ai.ListPrompts()
// ["analyst", "coder", "creative", "socrates"]

for _, name := range names {
    fmt.Println(name)
}
```

## Writing Prompts

### Best Practices

1. **Use Markdown** - Better readability, headers, formatting
2. **Document Variables** - Comment what `{{vars}}` are expected
3. **Keep Focused** - One persona/purpose per prompt
4. **Version Control** - Track prompt changes in git

### Example Prompt

```markdown
# Senior Developer

You are a pragmatic senior developer with {{years}} years of experience.

## Your Philosophy
- Simple > Clever
- Working > Perfect
- YAGNI and KISS above all

## Your Expertise
- Primary: {{language}}
- Style: {{style}}

## Your Output
- Clean, readable code
- Explain your reasoning
- Suggest improvements

<!-- Variables:
  - years: number of experience years
  - language: primary programming language
  - style: coding style preference
-->
```

## File Helpers

```go
// Load any file
content, err := ai.LoadFile("path/to/file.txt")
content := ai.MustLoadFile("path/to/file.txt")
```




