# GitHub Copilot Across Environments

A comprehensive guide to using GitHub Copilot in different development environments and platforms.

## 📋 Table of Contents

1. [Overview](#overview)
2. [Visual Studio Code](#visual-studio-code)
3. [Visual Studio](#visual-studio)
4. [JetBrains IDEs](#jetbrains-ides)
5. [GitHub Copilot CLI](#github-copilot-cli)
6. [GitHub.com](#githubcom)
7. [Neovim](#neovim)
8. [Comparing Environments](#comparing-environments)
9. [Best Practices by Environment](#best-practices-by-environment)

## Overview

GitHub Copilot is available across multiple development environments, each offering unique features and workflows. Understanding the strengths of each environment helps you maximize productivity.

### Available Platforms

| Platform       | Type            | Key Strengths                        |
| -------------- | --------------- | ------------------------------------ |
| VS Code        | Desktop IDE     | Full-featured, extensive extensions  |
| Visual Studio  | Desktop IDE     | Enterprise development, .NET focused |
| JetBrains IDEs | Desktop IDEs    | Language-specific optimizations      |
| Copilot CLI    | Command Line    | Terminal workflows, shell commands   |
| GitHub.com     | Web             | Code review, quick edits             |
| Neovim         | Terminal Editor | Lightweight, keyboard-driven         |

## Visual Studio Code

### Installation

Select **Use AI Features** from the Copilot status-bar menu and sign in with the GitHub account that has Copilot access. VS Code installs the required extensions automatically. See the [current VS Code setup guide](https://code.visualstudio.com/docs/setup/copilot).

### Key Features

#### 1. Inline Suggestions

**How it works:**

- Type code naturally
- Ghost text appears automatically
- Press Tab to accept

**Example:**

```javascript
// Type this comment and press Enter:
// Function to validate email address

// Copilot suggests full implementation
```

#### 2. Copilot Chat Panel

**Open:** `Ctrl+Alt+I` is the documented default for the Chat view on Windows/Linux. `Ctrl+I` opens Inline Chat in the editor. Shortcuts vary by OS, version, and keybinding profile; check Keyboard Shortcuts for your active bindings.

**Capabilities:**

```typescript
// Ask questions about code
"How does this async function work?";

// Get suggestions
"How can I optimize this loop?";

// Generate code
"Create a React component for user profile";

// Debug issues
"Why is this returning undefined?";
```

Slash commands depend on the selected chat harness and installed extensions. In the Copilot harness, type `/` in the Chat input to see the commands and skills available in that session. Treat command names from another editor or older guide as examples, not guarantees.

#### 3. Inline Chat

**Open:** `Ctrl+I` (Windows/Linux) or `Cmd+I` (Mac)

**Quick edits without leaving code:**

```javascript
// Place cursor in function, press Ctrl+I
// Type: "Add error handling"
// Changes appear inline
```

#### 4. Quick Actions

Context-menu actions depend on the editor, selection, and installed extensions. Check the editor context menu in your current setup. Use the Command Palette for Copilot commands and settings, searching keywords such as `GitHub Copilot`, `Copilot`, or `Chat`; context-menu actions are not Command Palette entries.

#### 5. Command Palette Integration

**Access:** `Ctrl+Shift+P` (Cmd+Shift+P)

Search the Command Palette for `GitHub Copilot`, `Copilot`, or `Chat` to discover commands and settings available in your installed editor and extension version. For context-aware actions, inspect the editor context menu. For chat slash commands, type `/` in the active Chat input.

### VS Code Settings

**Recommended configuration:**

```jsonc
{
  "github.copilot.enable": {
    "*": true,
    "yaml": false,
    "plaintext": false,
  },
  "editor.inlineSuggest.enabled": true,
  "github.copilot.editor.enableAutoCompletions": true,
  "github.copilot.chat.localeOverride": "en",
}
```

### Keyboard Shortcuts (VS Code)

| Action              | Windows/Linux                                 | macOS                    |
| ------------------- | --------------------------------------------- | ------------------------ |
| Accept suggestion   | Tab                                           | Tab                      |
| Reject suggestion   | Esc                                           | Esc                      |
| Next suggestion     | Alt+]                                         | Option+]                 |
| Previous suggestion | Alt+[                                         | Option+[                 |
| Trigger suggestion  | Alt+\                                         | Option+\                 |
| Open Chat view      | Ctrl+Alt+I (documented Windows/Linux default) | Check Keyboard Shortcuts |
| Inline Chat         | Ctrl+I                                        | Cmd+I                    |
| Show alternatives   | Check Keyboard Shortcuts                      | Check Keyboard Shortcuts |

### Best Use Cases

- **Web Development**: React, Vue, Angular, Node.js
- **Python**: Django, Flask, data science
- **General Purpose**: Multi-language projects
- **API Development**: REST, GraphQL
- **TypeScript**: Full type safety support

### Extensions Compatibility

Works well with:

- ESLint / Prettier
- GitLens
- Live Share
- Debugger extensions
- Language servers

## Visual Studio

### Installation

Visual Studio 2022 version 17.10 or later includes Copilot as a built-in component. Sign in with a GitHub account that has Copilot access and use the Copilot status icon in the upper-right area to check its state. Setup differs in older versions; see Microsoft's [current installation and state guidance](https://learn.microsoft.com/en-us/visualstudio/ide/visual-studio-github-copilot-install-and-states).

### Key Features

#### 1. Code Completions

Similar to VS Code but optimized for:

- C# development
- .NET frameworks
- ASP.NET Core
- XAML design
- Visual Basic

#### 2. Copilot Chat

**Open:** Use the Copilot status icon or Chat menu. Keyboard bindings vary by Visual Studio version and keymap; check **Tools > Options > Environment > Keyboard**.

**Features:**

- Context-aware suggestions
- Solution-wide understanding
- Project template awareness
- NuGet package integration

#### 3. IntelliCode Integration

Combines with Visual Studio IntelliCode:

- Enhanced completion ranking
- Team completions
- Whole-line completions

### Visual Studio Shortcuts

| Action              | Shortcut                                                 |
| ------------------- | -------------------------------------------------------- |
| Accept suggestion   | Tab                                                      |
| Next suggestion     | Alt+.                                                    |
| Previous suggestion | Alt+,                                                    |
| Accept word         | Ctrl+Right Arrow                                         |
| Open Chat           | Use the Copilot status menu; verify in Keyboard settings |
| Inline suggestions  | Alt+\                                                    |

### Best Use Cases

- **Enterprise .NET**: Large-scale C# applications
- **Desktop Apps**: WPF, WinForms, UWP
- **Game Development**: Unity projects
- **Mobile**: Xamarin applications
- **Cloud**: Azure integration

### Configuration

**Access:** Tools > Options > GitHub Copilot

**Settings:**

```
- Enable/disable Copilot
- Suggestion display options
- Language preferences
- Telemetry settings
```

## JetBrains IDEs

### Supported IDEs

- IntelliJ IDEA
- PyCharm
- WebStorm
- PhpStorm
- Rider
- GoLand
- RubyMine
- CLion
- DataGrip

### Installation

```
1. Open IDE (IntelliJ, PyCharm, etc.)
2. Settings/Preferences (Ctrl+Alt+S / Cmd+,)
3. Plugins
4. Search "GitHub Copilot"
5. Install plugin
6. Restart IDE
7. Sign in when prompted
```

### Key Features

#### 1. Language-Specific Optimization

Each IDE provides optimized suggestions:

**IntelliJ IDEA (Java):**

```java
// Understands Spring Boot patterns
// Suggests appropriate annotations
// Integrates with project structure

@RestController
@RequestMapping("/api/users")
public class UserController {
  // Copilot suggests CRUD operations
}
```

````

**PyCharm (Python):**
```python
# Understands Django/Flask patterns
# Suggests type hints
# Integrates with virtual env

# Django model with relationships
class BlogPost(models.Model):
    # Copilot suggests fields and Meta class
````

**WebStorm (JavaScript):**

```typescript
// React/Vue/Angular aware
// Suggests framework-specific patterns
// TypeScript type inference

// React component with hooks
const UserProfile: React.FC = () => {
  // Copilot suggests component logic
};
```

#### 2. Code Completion

**Inline suggestions:**

- Appears as you type
- Gray preview text
- Tab to accept
- Alt+] / Alt+[ for alternatives

#### 3. Copilot Chat

**Access:** Tools > Copilot > Open Chat

**Features:**

- Code explanation
- Refactoring suggestions
- Test generation
- Bug detection

### JetBrains Shortcuts

Keybindings vary by IDE version and keymap. Check the IDE's Keymap settings for the current Copilot actions.

| Action              | Windows/Linux    | macOS            |
| ------------------- | ---------------- | ---------------- |
| Accept suggestion   | Tab              | Tab              |
| Next suggestion     | Alt+]            | Option+]         |
| Previous suggestion | Alt+[            | Option+[         |
| Show alternatives   | Check IDE Keymap | Check IDE Keymap |
| Open Chat           | Tools menu       | Tools menu       |

### Best Use Cases

- **Java Enterprise**: IntelliJ IDEA
- **Python Development**: PyCharm
- **Web Development**: WebStorm
- **PHP Applications**: PhpStorm
- **C# (.NET Core)**: Rider
- **Go Development**: GoLand
- **Ruby/Rails**: RubyMine

### Configuration

**Access:** Settings > Tools > GitHub Copilot

**Options:**

```
- Enable/disable suggestions
- Language-specific settings
- Show inline suggestions
- Chat preferences
```

## GitHub Copilot CLI

### Installation

The current Copilot CLI supports Linux, macOS, and Windows from PowerShell or WSL. It requires eligible Copilot access unless you configure an eligible alternative provider or account; organization policy may disable CLI access.

On Windows, install with WinGet:

```powershell
winget install GitHub.Copilot
```

Or install with npm on supported platforms (Node.js 22 or later):

```bash
npm install -g @github/copilot
```

### Shell Integration

### Start an interactive session

1. Change to a project directory whose files you trust.
2. Run `copilot`. Confirm the directory only if you trust its contents; Copilot may read, modify, or execute files in and below it.
3. If prompted to authenticate, enter `/login` and follow the sign-in flow.
4. Ask a read-only question first, for example: `Summarize @README.md and list the test files. Do not edit files or run commands.`
5. Review tool permission requests and their scope before approving them. An approval may apply beyond a single command, depending on the option you choose; avoid blanket approvals for ordinary use.

You can ask the CLI to generate tests or perform other project tasks, but review its proposed changes and run the project's tests yourself. See GitHub's [current CLI usage guide](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/overview) and [permission guidance](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/configure-copilot-cli).

### Best Use Cases

- **System Administration**: File operations, permissions
- **DevOps**: Deployment scripts, automation
- **Git Operations**: Complex git commands
- **Data Processing**: Text processing, file manipulation
- **Troubleshooting**: Finding and fixing issues

### CLI Tips

1. **Be specific**: State the target, constraints, and expected result.
2. **Ask for explanations**: Request a plain-language explanation before running an unfamiliar command.
3. **Split complex tasks**: Handle multi-step operations in small, reviewable requests.
4. **Review permissions**: Approve only the tools and scope needed; avoid blanket approval in an ordinary project directory.

## GitHub.com

### Copilot on GitHub.com

GitHub Copilot is integrated into the GitHub web interface.

### Features

#### 1. Code Review Assistance

```
# In Pull Request:
- Explain code changes
- Suggest improvements
- Identify potential issues
- Review security concerns
```

#### 2. GitHub Copilot Chat

**Access:** Click Copilot icon in:

- File editor
- Pull requests
- Issues
- Discussions

**Capabilities:**

```
- Explain code in PR
- Suggest fixes for issues
- Help write better issue descriptions
- Generate PR descriptions
- Answer questions about repository
```

#### 3. Quick File Editing

**Usage:**

1. Navigate to file on GitHub
2. Click Edit button (pencil icon)
3. Make changes with Copilot assistance
4. Commit directly

#### 4. Codespaces Integration

**Copilot in GitHub Codespaces:**

Codespaces provides a VS Code-based cloud development environment, but do not assume every Copilot feature is available in every Codespaces setup. Availability can vary with the editor client and version, plan, extensions, and organization policy. Check the [official IDE feature matrix](https://docs.github.com/en/copilot/reference/copilot-feature-matrix) and current editor guidance; the matrix is in preview and its version entries may lag current releases.

### Best Use Cases

- **Code Review**: PR analysis and suggestions
- **Quick Fixes**: Small edits and patches
- **Documentation**: README updates
- **Issue Triage**: Understanding and responding to issues
- **Learning**: Exploring unfamiliar codebases

## Neovim

### Installation

```bash
# Install plugin using your plugin manager
# Example with vim-plug:

# Add to init.vim or init.lua
Plug 'github/copilot.vim'

# Install
:PlugInstall

# Authenticate
:Copilot setup
```

### Configuration

**Lua (init.lua):**

```lua
vim.g.copilot_no_tab_map = true
vim.api.nvim_set_keymap("i", "<C-J>", 'copilot#Accept("<CR>")', { silent = true, expr = true })

-- Disable for certain filetypes
vim.g.copilot_filetypes = {
  ["*"] = false,
  ["javascript"] = true,
  ["typescript"] = true,
  ["python"] = true,
}
```

### Keybindings

**Default:**

```
<C-]> (Ctrl+]) - Next suggestion
<C-[> (Ctrl+[) - Previous suggestion
<Tab> - Accept suggestion
```

**Custom:**

```vim
" Remap accept to Ctrl+J
imap <silent><script><expr> <C-J> copilot#Accept("\<CR>")
let g:copilot_no_tab_map = v:true
```

### Best Use Cases

- **Terminal-based Development**: Remote servers, SSH
- **Lightweight Editing**: Fast startup time
- **Keyboard-driven Workflow**: No mouse required
- **Tmux Integration**: Multiple panes with Copilot

## Comparing Environments

### IDE Feature Matrix

The official [Copilot feature matrix](https://docs.github.com/en/copilot/reference/copilot-feature-matrix) covers IDE support and IDE versions. The matrix is in public preview, and its version entries may lag current releases. The summary below uses the matrix's feature names and does not describe CLI or GitHub.com support.

| Feature               | VS Code | Visual Studio | JetBrains | Neovim |
| --------------------- | ------- | ------------- | --------- | ------ |
| Code completion       | ✅      | ✅            | ✅        | ✅     |
| Chat                  | ✅      | ✅            | ✅        | ❌     |
| Agent mode            | ✅      | ✅            | ✅        | ❌     |
| Copilot code review   | ✅      | ✅            | ✅        | ❌     |
| MCP                   | ✅      | ✅            | ✅        | ❌     |
| Next edit suggestions | ✅      | ✅            | ⚠️        | ❌     |
| Prompt files          | ✅      | ✅            | ⚠️        | ❌     |

Legend: ✅ Supported | ⚠️ Preview | ❌ Not supported in the matrix

### Surface-Specific Workflows

The CLI and GitHub.com are separate Copilot surfaces. Their capabilities should be evaluated using their own documentation rather than inferred from the IDE matrix.

| Surface     | Documented workflows                                                                                                     | Important conditions                                                                                                                                                                                   |
| ----------- | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Copilot CLI | Interactive project tasks, test generation, tool permissions, model selection, delegation, automation, and customization | Access, organization policy, permissions, model availability, and AI-credit usage can vary. See the [Copilot CLI documentation](https://docs.github.com/en/copilot/github-copilot-in-the-cli).         |
| GitHub.com  | Pull-request code review, review comments, suggested changes, and optional follow-up with Copilot cloud agent            | Availability, billing, organization policy, repository settings, and GitHub Actions runner access can vary. See [Copilot code review](https://docs.github.com/en/copilot/concepts/agents/code-review). |

For CLI-generated tests, review the proposed changes and run the project's tests yourself. For GitHub.com code review, treat Copilot's feedback as advisory and validate it with human review.

### Performance and Resource Use

Response time and resource use depend on the editor version, hardware, workload, network, and selected model. There is no fixed cross-editor speed or memory estimate here; measure in the environment you plan to use.

## Best Practices by Environment

### VS Code Best Practices

1. **Use Workspaces**: Group related projects
2. **Configure per-project**: `.vscode/settings.json`
3. **Leverage extensions**: ESLint, Prettier integration
4. **Use Chat for complex tasks**: Better than inline for architecture
5. **Enable auto-completions**: Faster suggestions

**Example Workflow:**

```typescript
// 1. Open workspace with related files
// 2. Use chat to plan implementation
// 3. Use inline suggestions for code
// 4. Use inline chat for refinements
// 5. Ask the available Chat or Agent workflow to propose tests, then run and review the test results
```

### Visual Studio Best Practices

1. **Solution-aware prompts**: Reference project structure
2. **Use with IntelliCode**: Combined AI benefits
3. **Leverage .NET knowledge**: Framework-specific prompts
4. **Chat for architecture**: Solution-wide decisions
5. **Quick actions integration**: Ctrl+. with Copilot

**Example Workflow:**

```csharp
// 1. Use solution explorer context
// 2. Generate interface in one file
// 3. Implement in another file
// 4. Copilot understands cross-file relationships
```

### JetBrains Best Practices

1. **Language-specific prompts**: Leverage IDE expertise
2. **Use framework templates**: Spring, Django, etc.
3. **Project structure awareness**: Reference project files
4. **Refactoring integration**: Use IDE refactoring + Copilot
5. **Database integration**: DataGrip with SQL generation

**Example Workflow:**

```python
# PyCharm workflow:
# 1. Define models in models.py
# 2. Generate views with framework knowledge
# 3. Create tests using pytest conventions
# 4. Copilot suggests Django-specific patterns
```

### CLI Best Practices

1. **Review before executing**: Always check suggestions
2. **Use for learning**: Understand commands before running
3. **Complex operations**: Break into steps
4. **Combine with man pages**: "explain command X"
5. **Save useful commands**: Create aliases

**Example Workflow:**

```text
Start `copilot` from a trusted project directory.
Ask: "Explain how this project runs its Python formatter. Do not edit files or run commands."
Review the explanation. If you ask Copilot to make changes, inspect its permission requests and the resulting diff.
```

### GitHub.com Best Practices

1. **Code review assistance**: Ask about PR changes
2. **Issue triage**: Generate response templates
3. **Documentation updates**: Quick README fixes
4. **PR descriptions**: Auto-generate from commits
5. **Learning codebases**: Ask about unfamiliar code

**Example Workflow:**

```
# In PR review:
# 1. Select changed code
# 2. Open Copilot chat
# 3. "Explain what this change does"
# 4. "Are there any potential issues?"
# 5. "Suggest improvements"
```

### Neovim Best Practices

1. **Configure keybindings**: Comfortable mappings
2. **Disable for some filetypes**: Avoid distractions
3. **Combine with LSP**: Language server + Copilot
4. **Terminal workflow**: Tmux + Neovim + Copilot
5. **Lightweight approach**: Use for focused coding

**Example Workflow:**

```vim
" 1. Open file in Neovim
" 2. Write comment describing function
" 3. Accept suggestion with custom key
" 4. Continue with keyboard-only workflow
```

## Multi-Environment Workflow

### Recommended Setup

**Development:**

- Primary IDE: VS Code / JetBrains (feature-rich)
- Quick edits: GitHub.com (code review)
- Terminal tasks: Copilot CLI (automation)
- Remote work: Neovim (SSH sessions)

**Example Day:**

```
Morning:
- VS Code for feature development
- Chat for architecture decisions
- Inline suggestions for implementation

Afternoon:
- GitHub.com for PR reviews
- CLI for deployment scripts
- VS Code for testing

Evening:
- Neovim on server for quick fixes
- CLI for monitoring tasks
```

## Troubleshooting Across Environments

### Common Issues

**All Environments:**

```
Issue: Suggestions not appearing
Fix:
1. Check internet connection
2. Verify subscription active
3. Restart IDE/editor
4. Check status in settings
```

**VS Code Specific:**

```
Issue: Extension conflicts
Fix:
1. Disable other AI assistants
2. Update all extensions
3. Clear extension cache
```

**JetBrains Specific:**

```
Issue: Slow suggestions
Fix:
1. Increase IDE memory (Help > Edit Custom VM Options)
2. Exclude build directories
3. Invalidate caches
```

**CLI Specific:**

```
Issue: Commands not working
Fix:
1. Reinstall CLI
2. Check shell configuration
3. Source profile again
```

## Next Steps

### Continue Learning

- [Getting Started Guide](getting-started.md)
- [Copilot Features](../cheatsheets/copilot-features.md)
- [Prompt Engineering](prompt-engineering-guide.md)
- [Responsible AI](responsible-ai.md)

### Recommended Reading

- [VS Code Copilot Docs](https://code.visualstudio.com/docs/editor/github-copilot)
- [Visual Studio Copilot](https://learn.microsoft.com/en-us/visualstudio/ide/visual-studio-github-copilot)
- [JetBrains Copilot](https://www.jetbrains.com/help/idea/github-copilot.html)
- [Copilot CLI Docs](https://githubnext.com/projects/copilot-cli)

---

**Choose the right environment for your task and maximize productivity with GitHub Copilot!**

_Each environment has unique strengths. Use the one that best fits your workflow._
