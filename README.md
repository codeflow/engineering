# Engineering Stacks

> AI-generated structured knowledge maps for engineering domains.

Engineering Stacks is a repository of structured `stack.json` files that define hierarchical knowledge trees for technologies, frameworks, tools, and engineering disciplines.

Each stack represents a structured domain map composed of topics and subtopics, designed to be both human-readable and machine-processable.

The objective is to standardize how engineering knowledge is structured, versioned, and consumed.

---

# 📦 Stack Model

Each stack follows this base structure:

```json
{
  "stack": "string",
  "topics": [
    {
      "topic": "string",
      "description": "string",
      "subtopics": [
        {
          "topic": "string",
          "description": "string"
        }
      ]
    }
  ]
}
