# Getting Started with GitHub Copilot

A comprehensive guide to installing, configuring, and using GitHub Copilot for the first time.

## 📋 Table of Contents

1. [Prerequisites](#prerequisites)
2. [Getting Access](#getting-access)
3. [Installation](#installation)
4. [First Steps](#first-steps)
5. [Your First Code Generation](#your-first-code-generation)
6. [Understanding Copilot Behavior](#understanding-copilot-behavior)
7. [Troubleshooting](#troubleshooting)

## Prerequisites

Before you begin, ensure you have:

- **GitHub Account**: Sign in with the account that has Copilot access.
- **Copilot Access**: This may be Copilot Free, an eligible education plan, an individual plan, or an organization-provided seat; available features depend on plan and policy.
- **Supported Editor**: Check the current [Copilot setup guide](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/set-up-copilot/install-copilot-extension) for your editor and version.

- **Internet Connection**: Required for Copilot to function
- **Programming Knowledge**: Basic understanding of at least one programming language

## Getting Access

### Step 1: Choose an Access Path

1. Review the current [GitHub Copilot plans](https://docs.github.com/en/copilot/get-started/plans).
2. Every GitHub account can use Copilot Free; paid individual plans and Copilot Student provide different access and allowances. Verified students may be eligible for Copilot Student.
3. Organizations may provide access through a managed plan or seat. Ask your administrator about eligibility, enabled features, and policy restrictions.
4. Plan names, included usage, prices, and offers can change. Do not assume a free trial is available; check the current plan page before signing up.

### Step 2: Verify Access and Usage

1. Open [Copilot settings](https://github.com/settings/copilot) and confirm the signed-in GitHub account and available access.
2. Check the Copilot usage dashboard for your plan's current allowance and consumption. Chat and other model-based features use GitHub AI Credits; the amount depends on factors such as model and interaction size. Inline completions can have separate limits and billing treatment.
3. Most current plans use AI Credits. A legacy premium-request model remains for some existing Copilot Pro or Pro+ annual subscribers who stayed on that billing model; see GitHub's [legacy billing guidance](https://docs.github.com/en/copilot/concepts/billing/copilot-requests).
4. If your organization provides Copilot, ask your administrator about seat assignment, spending controls, and feature policies.

Copilot usage and GitHub Codespaces compute or storage are billed separately. Check the current [Codespaces billing guidance](https://docs.github.com/en/billing/concepts/product-billing/github-codespaces) before starting a Codespace.

### Education Eligibility

Verified students may qualify for Copilot Student through [GitHub Education](https://education.github.com). Eligibility and verification requirements can change; follow the current Education guidance and check your account for access after verification. Do not assume every teacher or student receives the same plan or allowance.

## Installation

### Visual Studio Code

#### Recommended setup

1. Hover over the Copilot icon in the Status Bar and select **Use AI Features**.
2. Sign in with the GitHub account that has Copilot access. If eligible, signing in can enroll you in Copilot Free.
3. VS Code installs the required extensions automatically; you do not need to install separate Copilot and Chat extensions manually.
4. Use the Copilot status menu to check the active account and service state. See the current [VS Code setup guide](https://code.visualstudio.com/docs/setup/copilot) if the labels or flow differ in your version.

### Visual Studio 2022

For Visual Studio 2022 version 17.10 or later, Copilot is included as a built-in component. Sign in to Visual Studio with the GitHub account that has Copilot access, then use the Copilot status icon in the upper-right area to check its state. Older versions have a different setup flow. Follow Microsoft's current [installation and state guidance](https://learn.microsoft.com/en-us/visualstudio/ide/visual-studio-github-copilot-install-and-states).

### JetBrains IDEs (IntelliJ, PyCharm, WebStorm, etc.)

Install the GitHub Copilot plugin from your IDE's Plugins Marketplace, restart if prompted, and sign in with the GitHub account that has Copilot access. IDE and plugin requirements change; check the current [GitHub setup guide](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/set-up-copilot/install-copilot-extension) for your JetBrains version.

### GitHub Copilot CLI

The current Copilot CLI runs in a terminal on Linux, macOS, and Windows (PowerShell or WSL). Access requires an eligible Copilot plan unless you configure an eligible alternative provider, and an organization administrator can disable CLI access.

Install using one of GitHub's documented methods. On Windows, use WinGet:

```powershell
winget install GitHub.Copilot
```

Or install with npm on supported platforms (Node.js 22 or later):

```bash
npm install -g @github/copilot
```

Start `copilot` from a project directory you trust. On first launch, confirm the directory only if you trust its contents; use `/login` if prompted to authenticate. Copilot CLI can read, modify, and execute files in the trusted directory, and may request permission for tools. Review each request and its scope before approving it.

For a first, read-only prompt, try: `Summarize @README.md and list the test files. Do not edit files or run commands.` See the current [installation guide](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli) and [usage guide](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/overview) for platform and account details.

## First Steps

### 1. Verify Copilot is Active

**VS Code:**

- Check status bar for Copilot icon
- Icon should show checkmark (✓)
- Click icon to see details

**Visual Studio:**

- Check status bar bottom right
- Look for "Copilot" indicator

**JetBrains:**

- Check bottom status bar
- Copilot icon should be visible

### 2. Configure Basic Settings

**VS Code Settings (settings.json):**

```json
{
  "github.copilot.enable": {
    "*": true
  },
  "editor.inlineSuggest.enabled": true,
  "github.copilot.editor.enableAutoCompletions": true
}
```

**Access Settings:**

- File > Preferences > Settings (Ctrl+,)
- Search for "Copilot"
- Adjust preferences

### 3. Create a Test File

Create a simple test file to try Copilot:

**JavaScript/TypeScript:**

```javascript
// test.js or test.ts
```

**Python:**

```python
# test.py
```

**Java:**

```java
// Test.java
```

## Your First Code Generation

### Exercise 1: Simple Function

Let's generate your first function with Copilot!

1. **Open your test file**

2. **Write a comment describing what you want:**

```python
# Function to calculate the area of a circle
# Parameter: radius (float)
# Returns: area (float)
```

3. **Press Enter and wait**
   - Copilot will suggest a function
   - You'll see ghost text (gray)

4. **Review the suggestion:**

```python
def calculate_circle_area(radius):
    import math
    return math.pi * radius ** 2
```

5. **Accept the suggestion:**
   - Press **Tab** to accept
   - Or **Esc** to reject

6. **Test the generated code:**

```python
# Test it
print(calculate_circle_area(5))  # Should print ~78.54
```

### Exercise 2: Multiple Suggestions

Try getting alternative suggestions:

1. **Write the same comment again:**

```javascript
// Function to reverse a string
```

2. **Wait for initial suggestion**

3. **View alternatives:**
   - Press **Alt+]** (Windows/Linux) or **Option+]** (Mac) for next
   - Press **Alt+[** (Windows/Linux) or **Option+[** (Mac) for previous

4. **Or see all 10 suggestions:**
5. **To compare alternatives:**
   - Use the next and previous controls in the inline suggestion toolbar, or check the Keyboard Shortcuts view for commands available in your editor version.

### Exercise 3: Using Copilot Chat

1. **Open Copilot Chat:**
   - In current VS Code documentation, **Ctrl+Alt+I** is the default on Windows/Linux. Shortcuts vary by operating system, version, and keybinding profile; check the Keyboard Shortcuts view or use the Chat icon.
   - Or click Chat icon in sidebar

2. **Ask a question:**

```
"How do I read a JSON file in Python?"
```

3. **Review the response:**
   - Copilot provides code example
   - Includes explanations
   - Suggests best practices

4. **Try follow-up questions:**

```
"Now add error handling to that code"
```

### Exercise 4: Inline Chat

1. **Place cursor in your code**

2. **Open inline chat:**
   - Press **Ctrl+I** (Cmd+I on Mac)

3. **Type a request:**

```
"Add type hints to this function"
```

4. **Review and accept changes:**
   - Changes appear inline
   - Click Accept or Reject

## Understanding Copilot Behavior

### Exercise 5: Review a small agent task

Use a disposable practice project you trust that already has a small function and its tests. Do not use production code or sensitive data for this first task.

1. In Chat, choose Ask if that mode is available. Attach the relevant source and test files with `#` references or Add Context, then ask Copilot to explain the behavior and point to the tests without making changes.
2. Check the explanation against the files. If your client offers Agent mode, start a separate, narrowly scoped task. For example: `Using #src/calculator.py and #tests/test_calculator.py, add one test for the zero-input case. Do not change production code or unrelated files. Tell me the test command before running it.` Replace the example paths and case with files from your project.
3. Review the proposed work and any tool permission requests. Manual permissions do not prompt for every file edit; edits may already be saved. Inspect the diff and all changed and untracked files before keeping the result.
4. Ask Copilot to run the relevant test command, then inspect the actual command and output. Run the tests yourself when possible; a summary that tests passed is not proof they ran.
5. If the result is unexpected, stop and inspect the workspace. Stopping does not undo completed actions, and checkpoints do not reverse terminal commands or external changes. See the [VS Code security guidance](https://code.visualstudio.com/docs/agents/run/security#_approvals-and-review).

Mode names and controls vary by client, harness, plan, and organization policy. Use the mode picker and type `/` in the chat input to discover the options available in your session.

### How Copilot Works

Context and capabilities depend on the surface and workflow:

- **Inline suggestions** use the current editing context and can draw on open files. Review each suggestion before accepting it.
- **Chat** uses the prompt and context you explicitly add, such as selected code, files, folders, symbols, or search results. Opening a file does not guarantee that its full contents are attached to a chat request.
- **Agent workflows** can search and read accessible files, edit files, and run tools or commands when permitted. Review their actions and results.
- **Models and context limits** vary by model, client, plan, and policy. There is no single fixed context-window size or one model used for every Copilot interaction.
- **Memory and instructions** are optional and surface- or policy-dependent. Memory can preserve selected repository facts or preferences when available and enabled; instructions guide responses but are not security controls.

For current UI and model options, see the [VS Code AI features guide](https://code.visualstudio.com/docs/agents/reference/ai-features-cheat-sheet), [chat context guide](https://code.visualstudio.com/docs/chat/copilot-chat-context), and [Copilot Memory documentation](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory).

### What Influences Suggestions

**Quality Factors:**

1. **Clear Comments**
   - Detailed descriptions
   - Expected inputs/outputs
   - Edge cases mentioned

2. **Context Richness**
   - Existing code structure
   - Import statements
   - Variable names
   - Code patterns

3. **File Type**
   - Correct extension (.py, .js, etc.)
   - Proper syntax
   - Language conventions

4. **Coding Style**
   - Consistent formatting
   - Naming conventions
   - Project patterns

### What Copilot Knows

Capabilities and context depend on the editor, workflow, account, and enabled tools. Inline suggestions use the current editing context. Chat can use context you attach or select. Agent workflows may search and read workspace files, run commands, or use configured tools and connected services when permitted. Review requested actions and results, and grant only the access needed for the task.

Do not assume that a file is protected because it is closed, outside the workspace, or contains a secret. Do not put credentials or sensitive data in prompts or files supplied as context. Possible access is not the same as automatic collection or model training; review the current [Copilot policies](https://docs.github.com/en/copilot/how-tos/manage-your-account/manage-policies), [content exclusion limitations](https://docs.github.com/en/copilot/concepts/context/content-exclusion), and your organization's rules.

Copilot can produce incorrect or insecure output and cannot guarantee that code fits your requirements, is license-compatible, or is safe to deploy. Review, test, and validate generated work.

### Response Time

**Typical delays:**

- Instant completions: Common patterns
- 1-2 seconds: Complex functions
- 3-5 seconds: Large code blocks
- May vary with connection speed

**If slow:**

- Check internet connection
- Reduce open files
- Restart IDE
- Check Copilot status

## Troubleshooting

### Copilot Not Showing Suggestions

**Check List:**

1. **Verify Activation**
   - Check status bar icon
   - Should show ✓ not ×
   - Click icon for details

2. **Check Subscription**
   - Confirm VS Code is signed in to the GitHub account with Copilot access.
   - If access is organization-provided, check with your administrator about seat assignment and policy.
   - Review the [Copilot usage dashboard](https://code.visualstudio.com/docs/agents/agent-troubleshooting/faq#_how-can-i-monitor-my-copilot-usage) for your current allowance and consumption.
   - Check [GitHub service status](https://www.githubstatus.com/) if the service appears unavailable.

3. **Enable Suggestions**

```json
// VS Code settings.json
{
  "github.copilot.enable": {
    "*": true
  },
  "editor.inlineSuggest.enabled": true
}
```

4. **Restart IDE**
   - Close completely
   - Reopen
   - Wait for Copilot to initialize

5. **Re-authenticate**
   - Sign out of GitHub
   - Sign back in
   - Authorize Copilot

### Poor Quality Suggestions

**Improvement Steps:**

1. **Add More Context**
   - Write detailed comments
   - Include examples
   - Show expected format

2. **Improve Naming**
   - Use descriptive names
   - Follow conventions
   - Be consistent

3. **Provide Examples**

```python
# Format phone numbers
# Example: "1234567890" -> "(123) 456-7890"
```

4. **Split Complex Tasks**
   - Break into smaller functions
   - Generate piece by piece
   - Refine iteratively

### Extension Issues

**VS Code Problems:**

1. **Update Extension**
   - Extensions view
   - Check for updates
   - Install latest version

2. **Avoid manual cache deletion as a generic fix**
   - Extension storage locations and effects vary by platform and version.
   - Follow current official troubleshooting guidance or ask your administrator before removing extension data; treat deletion as a verified last resort.

3. **Reinstall Extension**
   - Uninstall Copilot
   - Restart VS Code
   - Reinstall from marketplace

### Network Issues

**Connection Problems:**

1. **Check account, service, and network status**
   - Confirm your Copilot access and organization policy
   - Check [GitHub service status](https://www.githubstatus.com/) and the affected editor's [VS Code network diagnostics](https://code.visualstudio.com/docs/agents/agent-troubleshooting/troubleshooting#_collect-network-diagnostics)
   - Ask your administrator which services and proxy settings are required for your environment

2. **Proxy Configuration**

```json
// VS Code settings.json, when your environment requires a proxy
{
  "http.proxy": "http://proxy.company.com:8080"
}
```

    - Do not disable certificate verification. If a managed proxy intercepts HTTPS, ask your administrator to configure its trusted certificate using the current [VS Code network guidance](https://code.visualstudio.com/docs/setup/network).

3. **VPN Issues**
   - Try disconnecting VPN
   - Check VPN allows GitHub API
   - Contact IT if corporate VPN

## Next Steps

### Continue Learning

1. **Read Cheat Sheets:**
   - [Copilot Basics](../cheatsheets/copilot-basics.md)
   - [Prompt Engineering](../cheatsheets/prompt-engineering.md)
   - [Copilot Features](../cheatsheets/copilot-features.md)

2. **Practice Exercises:**
   - Complete [Exercises](../cheatsheets/exercises.md)
   - Follow the entry point listed for each exercise; some use a GitHub exercise page and others use Codespaces.

3. **Explore Advanced Features:**
   - Try Copilot Chat
   - Use inline chat
   - Generate tests

4. **Learn Best Practices:**
   - [Responsible AI Guide](responsible-ai.md)
   - [Prompt Engineering Guide](prompt-engineering-guide.md)
   - [Copilot Across Environments](copilot-across-environments.md)

### Join the Community

- [GitHub Community Discussions](https://github.com/orgs/community/discussions/categories/copilot)
- [Stack Overflow - github-copilot tag](https://stackoverflow.com/questions/tagged/github-copilot)
- [GitHub Blog](https://github.blog/tag/github-copilot/)

### Get Help

- **Documentation**: https://docs.github.com/en/copilot
- **Support**: https://support.github.com
- **Feedback**: Copilot icon > "Send Feedback"

## Quick Reference Card

**Essential Shortcuts (VS Code):**

| Action            | Shortcut                                                                     |
| ----------------- | ---------------------------------------------------------------------------- |
| Accept            | Tab                                                                          |
| Reject            | Esc                                                                          |
| Next suggestion   | Alt+] (Option+])                                                             |
| Previous          | Alt+[ (Option+[)                                                             |
| Open Chat         | Ctrl+Alt+I (Windows/Linux default); check Keyboard Shortcuts on other setups |
| Inline Chat       | Ctrl+I (Cmd+I)                                                               |
| Show alternatives | Use the inline suggestion toolbar; check Keyboard Shortcuts                  |

**First Steps:**

1. ✓ Install extension
2. ✓ Sign in to GitHub
3. ✓ Verify active status
4. ✓ Write comment
5. ✓ Accept suggestion
6. ✓ Test generated code

---

**Congratulations!** You're now ready to use GitHub Copilot effectively. Practice regularly, and you'll become proficient in AI-assisted development!

_For questions or issues, refer to the [Troubleshooting](#troubleshooting) section or visit the [GitHub Copilot documentation](https://docs.github.com/en/copilot)._
