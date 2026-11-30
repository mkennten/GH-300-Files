# GitHub Copilot Basics Cheat Sheet

Quick reference for essential GitHub Copilot commands, shortcuts, and basic usage patterns.

## 🚀 Getting Started

### Installation

**VS Code:** Select **Use AI Features** from the Copilot status-bar menu and sign in. VS Code installs the required extensions automatically. See the [current setup guide](https://code.visualstudio.com/docs/setup/copilot).

**Visual Studio:** Copilot is a built-in component in Visual Studio 2022 version 17.10 or later. Sign in with an account that has Copilot access; see Microsoft's [installation and state guidance](https://learn.microsoft.com/en-us/visualstudio/ide/visual-studio-github-copilot-install-and-states) for current and older versions.

**JetBrains IDEs:** Install the GitHub Copilot plugin from the IDE's Plugins Marketplace and sign in. Requirements vary; see the [current GitHub setup guide](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/set-up-copilot/install-copilot-extension).

## ⌨️ Keyboard Shortcuts

### VS Code

| Action              | Windows/Linux                        | macOS                    |
| ------------------- | ------------------------------------ | ------------------------ |
| Accept suggestion   | `Tab`                                | `Tab`                    |
| Dismiss suggestion  | `Esc`                                | `Esc`                    |
| Next suggestion     | `Alt+]`                              | `Option+]`               |
| Previous suggestion | `Alt+[`                              | `Option+[`               |
| Trigger suggestion  | `Alt+\`                              | `Option+\`               |
| Open Copilot Chat   | `Ctrl+Alt+I` (Windows/Linux default) | Check Keyboard Shortcuts |
| Inline Chat         | `Ctrl+I`                             | `Cmd+I`                  |
| Show alternatives   | Check Keyboard Shortcuts             | Check Keyboard Shortcuts |

Shortcuts vary by operating system, version, and keybinding profile. The Chat shortcut above is the documented Windows/Linux default; check the Keyboard Shortcuts view in your editor for the active binding.

### Visual Studio

| Action              | Shortcut                                                  |
| ------------------- | --------------------------------------------------------- |
| Accept suggestion   | `Tab`                                                     |
| Next suggestion     | `Alt+.`                                                   |
| Previous suggestion | `Alt+,`                                                   |
| Accept word         | `Ctrl+Right Arrow`                                        |
| Open Copilot Chat   | Use the Copilot status menu; verify in Keyboard Shortcuts |

### JetBrains IDEs

| Action              | Windows/Linux    | macOS            |
| ------------------- | ---------------- | ---------------- |
| Accept suggestion   | `Tab`            | `Tab`            |
| Next suggestion     | `Alt+]`          | `Option+]`       |
| Previous suggestion | `Alt+[`          | `Option+[`       |
| Show alternatives   | Check IDE Keymap | Check IDE Keymap |

## 💻 Basic Usage Patterns

### 1. Function Generation

**Pattern:** Write a descriptive comment, then press Enter

```javascript
// Function to calculate the factorial of a number
// [Copilot will suggest the implementation]
```

### 2. Code Completion

**Pattern:** Start typing, let Copilot complete

```python
def fibonacci(n):
    # Start typing 'if' and Copilot suggests the rest
```

### 3. Test Generation

**Pattern:** Write a test name, get implementation

```typescript
// Test: should validate email format
test("should validate email format", () => {
  // Copilot suggests test implementation
});
```

### 4. Documentation

**Pattern:** Add comment starter, get full documentation

```java
/**
 * [Copilot suggests JavaDoc]
 */
public void processPayment(double amount) {
    // implementation
}
```

## 🎯 Language Support

### Commonly Used Languages

This is an illustrative set of commonly used languages, not an official support ranking. Copilot works across languages supported by the active editor and harness; availability and completion quality can vary by language, client, model, and context. See the [official Copilot feature matrix](https://docs.github.com/en/copilot/reference/copilot-feature-matrix) for feature support by IDE and version.

- Python
- JavaScript/TypeScript
- Java
- C#
- C/C++
- Go
- Ruby
- PHP

### Good Support

- Swift
- Kotlin
- Rust
- Scala
- R
- Shell scripts

### Supported Frameworks & Libraries

- React, Vue, Angular
- Node.js, Express
- Django, Flask
- Spring Boot
- .NET Core
- And many more...

## 🔧 Configuration

### Enable/Disable Copilot

**VS Code:**

```
1. Click Copilot icon in status bar, or
2. Command Palette: "GitHub Copilot: Enable/Disable"
```

**Disable for specific languages:**

```json
// settings.json
{
  "github.copilot.enable": {
    "*": true,
    "yaml": false,
    "plaintext": false
  }
}
```

### Advanced Settings

```json
// VS Code settings.json
{
  "github.copilot.inlineSuggest.enable": true,
  "editor.inlineSuggest.enabled": true,
  "github.copilot.editor.enableAutoCompletions": true
}
```

## 💬 Copilot Chat Basics

### Chat Commands

Ask for the task in plain language, for example:

| Task           | Example request                                           |
| -------------- | --------------------------------------------------------- |
| Explain code   | "Explain the selected function and its edge cases."       |
| Suggest a fix  | "Find the cause of this error and suggest a minimal fix." |
| Generate tests | "Propose tests for these boundary cases."                 |

Slash commands vary by editor, harness, extensions, and version. In VS Code's Copilot harness, type `/` in the chat input to see commands and installed skills available in that session.

In clients that expose them, `/explain` and `/fix` remain valid slash commands. Type them in the Chat input, not the Command Palette, and confirm availability by typing `/` in the active session.

### Using Chat

```
1. Select or attach relevant code in Chat.
2. Ask a specific question. If your editor has a Copilot context-menu action, its label and availability may vary by version.
```

**Example Questions:**

- "How does this function work?"
- "Can you optimize this code?"
- "What are potential bugs here?"
- "Generate tests for this class"

## 🎨 Inline Chat

**Quick edits without leaving your code:**

```
1. Place cursor in code
2. Press Ctrl+I (Cmd+I on Mac)
3. Type your request:
   - "Add error handling"
   - "Add comments"
   - "Refactor to use async/await"
```

## ⚡ Quick Tips

### Getting Better Suggestions

1. **Write clear comments**

   ```python
   # Calculate compound interest with principal, rate, and time
   ```

2. **Provide context**

   ```javascript
   // Using the User class defined above
   // Create a function to validate user credentials
   ```

3. **Use descriptive names**

   ```java
   // Good: calculateMonthlyPayment
   // Bad: calc
   ```

4. **Include examples**
   ```python
   # Parse date string (e.g., "2024-01-15") to datetime object
   ```

### Accepting Suggestions

- **Tab**: Accept entire suggestion
- **Ctrl+Right Arrow**: Accept next word
- **Esc**: Reject suggestion
- **Keep typing**: Refine the suggestion

## 🚫 Common Issues

### Copilot Not Working?

1. **Check Status Bar**: Ensure Copilot icon shows as active
2. **Check Subscription**: Verify your GitHub Copilot subscription is active
3. **Restart IDE**: Sometimes a restart resolves connection issues
4. **Check Internet**: Copilot requires internet connection
5. **Sign Out/In**: Try signing out and back in to GitHub

### Poor Suggestions?

1. **Add more context**: Include comments and surrounding code
2. **Be specific**: Clear, detailed prompts work better
3. **Try different wording**: Rephrase your comment
4. **Provide examples**: Show the expected format
5. **Use appropriate language**: Ensure correct file extension

## 📊 Monitoring Usage

### View Copilot Activity

**VS Code:**

```
1. Click Copilot icon in status bar
2. View "Copilot: Show Output"
```

### Telemetry

Telemetry and data handling are controlled separately by the editor, extension, Copilot product, and your account or organization. In VS Code, `telemetry.telemetryLevel` controls VS Code telemetry; it does not turn off Copilot service data handling or telemetry from every extension. Check the current Copilot and organization policies for your account.

## 🔒 Privacy & Security

### What Copilot Can Access

Context depends on the surface and workflow. Inline suggestions, chat, and agent workflows can use different context. Chat may use files you attach or select; agent workflows may inspect workspace files, run commands, or use configured tools and services when permitted. Review tool requests and results, and limit access to what the task needs.

Do not include secrets, credentials, or sensitive customer data in prompts or files provided as context. Possible access does not mean that every file is automatically collected or used to train a model. Review the current [Copilot policies](https://docs.github.com/en/copilot/how-tos/manage-your-account/manage-policies) and [content exclusion limitations](https://docs.github.com/en/copilot/concepts/context/content-exclusion); exclusion is a guardrail, not an operating-system security boundary, and support varies by product and workflow. Third-party models, agents, and tools may have separate data terms, so check their provider policies before sharing sensitive material.

### Best Practices

- ✅ Review all generated code
- ✅ Don't include secrets in prompts
- ✅ Validate security implications
- ✅ Check license compatibility
- ❌ Don't blindly accept suggestions
- ❌ Don't commit without review

## 📚 Next Steps

1. **Practice**: Try generating different types of code
2. **Experiment**: Test different prompting styles
3. **Learn Prompt Engineering**: Check out [prompt-engineering.md](prompt-engineering.md)
4. **Explore Advanced Features**: See [copilot-features.md](copilot-features.md)
5. **Read Responsible AI Guide**: Review [../guides/responsible-ai.md](../guides/responsible-ai.md)

## 🔗 Resources

- [Official Documentation](https://docs.github.com/en/copilot)
- [VS Code Extension](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot)
- [Community Forum](https://github.com/orgs/community/discussions/categories/copilot)
- [Getting Started Guide](../guides/getting-started.md)

---

_Keep this cheat sheet handy as you start your journey with GitHub Copilot!_
