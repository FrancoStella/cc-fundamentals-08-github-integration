# Claude Code Features: Slash Commands, Hooks, and Plugins

A reference spec explaining the three main extension mechanisms in Claude Code and when to use each.

---

## Slash Commands

### What They Are
Slash commands are custom, reusable prompts you invoke by typing `/command-name` in the Claude Code interface. They are defined as Markdown files stored in `.claude/commands/`.

### How They Work
1. Create a `.md` file in `.claude/commands/` (e.g., `.claude/commands/review.md`)
2. Write the prompt content inside the file
3. Invoke it in Claude Code with `/review`

Claude executes the file's content as a prompt, optionally with arguments passed via `$ARGUMENTS`.

### File Structure
```
.claude/
└── commands/
    ├── review.md       # invoked as /review
    ├── deploy.md       # invoked as /deploy
    └── summarize.md    # invoked as /summarize
```

### Example
```markdown
<!-- .claude/commands/review.md -->
Review the following code for bugs, security issues, and style problems.
Focus on: $ARGUMENTS
```

Invoked as: `/review authentication logic`

### Scope
| Location | Availability |
|---|---|
| `.claude/commands/` (project) | Only in that project |
| `~/.claude/commands/` (global) | In all projects |

### Best For
- Repetitive prompts you run often (code review, test generation, changelog)
- Standardizing workflows across a team (everyone uses `/deploy` the same way)
- Encoding project-specific conventions into a reusable shortcut

---

## Hooks

### What They Are
Hooks are shell commands that Claude Code automatically executes at specific lifecycle events — before or after tool calls, on session stop, or when a sub-agent completes. They are configured in `settings.json`.

### How They Work
Hooks intercept Claude's workflow at defined event points. Claude does not decide when to run them — they fire unconditionally based on the event. This makes them reliable for enforcement and automation.

### Configuration
```json
// .claude/settings.json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'About to run a Bash command'"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Write",
        "hooks": [
          {
            "type": "command",
            "command": "npm run lint --fix"
          }
        ]
      }
    ]
  }
}
```

### Available Events
| Event | When It Fires |
|---|---|
| `PreToolUse` | Before Claude calls any tool |
| `PostToolUse` | After a tool call completes |
| `Notification` | When Claude sends a desktop notification |
| `Stop` | When Claude finishes its turn |
| `SubagentStop` | When a sub-agent finishes |

### Hook Output Behavior
- **Exit code 0**: Hook succeeded, Claude continues normally
- **Exit code 2**: Claude reads stdout as a blocking error message and stops the tool call
- **Other non-zero**: Claude logs the error but continues

### Best For
- Enforcing policies (block dangerous shell commands, require lint to pass)
- Automatic formatting on every file write
- Logging or auditing tool usage
- Running tests after code changes
- Sending notifications on completion

---

## Plugins (MCP Servers)

### What They Are
Plugins in Claude Code are **MCP (Model Context Protocol) servers** — external processes that expose additional tools, resources, and prompts to Claude. They extend what Claude *can do* beyond its built-in capabilities.

### How They Work
An MCP server runs as a separate process (local or remote) that communicates with Claude Code over a standard protocol. Once connected, its tools appear alongside Claude's native tools and Claude can call them during a session.

### Configuration
```json
// .claude/settings.json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
      }
    },
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres", "postgresql://localhost/mydb"]
    }
  }
}
```

Or via CLI: `claude mcp add <name> <command>`

### What MCP Servers Can Expose
| Capability | Description |
|---|---|
| **Tools** | Functions Claude can call (e.g., query a database, search the web) |
| **Resources** | Data sources Claude can read (e.g., files, API endpoints) |
| **Prompts** | Pre-written prompt templates the server provides |

### Best For
- Connecting Claude to external services (GitHub, Slack, databases, APIs)
- Giving Claude access to domain-specific tools not built into Claude Code
- Sharing tool infrastructure across a team via a hosted MCP server
- Extending Claude's capabilities without modifying its core behavior

---

## Comparison at a Glance

| | Slash Commands | Hooks | Plugins (MCP) |
|---|---|---|---|
| **Purpose** | Reusable prompt shortcuts | Lifecycle automation & enforcement | New tools & external integrations |
| **Triggered by** | User typing `/command` | Claude Code events (automatic) | Claude choosing to call a tool |
| **Defined in** | `.claude/commands/*.md` | `settings.json` under `"hooks"` | `settings.json` under `"mcpServers"` |
| **Language** | Markdown (prompt text) | Any shell command | Any language (runs as a server) |
| **Runs as** | Prompt injected to Claude | Shell process on the host | Separate long-running process |
| **User control** | Explicit (user invokes it) | Implicit (fires automatically) | Implicit (Claude decides to use it) |
| **Best analogy** | Keyboard macro / alias | Git hooks / CI pipeline step | VS Code extension / API integration |

---

## Decision Guide

```
Need a reusable prompt shortcut?
  → Slash Command

Need to run something automatically when Claude uses a tool or finishes?
  → Hook

Need to give Claude access to an external service or new capability?
  → Plugin (MCP Server)
```

---

## Further Reading

- [Claude Code Slash Commands](https://docs.anthropic.com/en/docs/claude-code/slash-commands)
- [Claude Code Hooks](https://docs.anthropic.com/en/docs/claude-code/hooks)
- [Model Context Protocol (MCP)](https://docs.anthropic.com/en/docs/claude-code/mcp)
