# GitHub Copilot Templates

Reusable templates and examples for common GitHub Copilot prompts and code generation scenarios.

## 📁 Directory Structure

```
templates/
├── prompt-templates/     # Common prompt patterns for code generation
└── code-snippets/       # Example scenarios for code generation
```

## 🎯 Prompt Templates

The prompt templates are starting points you can adapt to your project and Copilot surface. The repository currently includes:

- [Function generation](prompt-templates/function-generation.md)
- [Class creation](prompt-templates/class-creation.md)

## 💻 Code Snippets

The code-snippet directory currently contains [API examples](code-snippets/api-examples.md). Treat snippets as examples to review and test, not as verified production code.

## 🚀 How to Use

### Using Prompt Templates

1. Choose a template that fits the task and adapt its requirements, constraints, and expected result.
2. Use it as a code comment for inline suggestions, or include it in Chat or an agent request.
3. For Chat or agent work, attach the relevant files explicitly and state what should remain unchanged.
4. Review the proposed edits and run the relevant checks before relying on the result.

### Using Code Snippets

1. Browse the `code-snippets/` directory and find a relevant example.
2. Check its assumptions and adapt it to your project.
3. Review, test, and validate any code before using it.

## 📚 Best Practices

- **Customize templates**: Adapt to your specific needs
- **Add context**: Include relevant information
- **Be specific**: Provide details about requirements
- **Iterate**: Refine prompts based on results
- **Test thoroughly**: Always validate generated code

## 🔗 Related Resources

- [Prompt Engineering Guide](../guides/prompt-engineering-guide.md)
- [Prompt Engineering Cheat Sheet](../cheatsheets/prompt-engineering.md)
- [Copilot Basics](../cheatsheets/copilot-basics.md)
- [Exercises](../cheatsheets/exercises.md)

---

_These templates are starting points. Adapt them to your project's specific requirements and coding standards._
