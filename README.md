# Command Validator

A security validation hook for Claude Code that blocks dangerous bash commands before execution.

## What it does

- **Denies** `rm -rf` commands (any form: `-rf`, `-fr`, `-r -f`)
- **Asks for confirmation** on dangerous commands (`sudo`, `chmod`, `chown`, `dd`, `kill`, etc.)
- **Allows** everything else (git, npm, ls, cat, etc.)

## Quick Setup

### 1. Clone and install

```bash
git clone <this-repo> ~/.claude/command-validator
cd ~/.claude/command-validator
bun install
```

### 2. Configure Claude Code

Add the hook to your Claude Code settings (`~/.claude/settings.json`):

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "bun ~/.claude/command-validator/src/cli.ts"
          }
        ]
      }
    ]
  }
}
```

### 3. Done!

Claude Code will now validate every bash command before running it.

## How it works

The validator reads Claude Code's hook input from stdin and outputs a permission decision:

| Command type | Action | Example |
|---|---|---|
| Safe commands | `allow` — runs normally | `ls`, `git status`, `npm install` |
| Dangerous commands | `ask` — prompts for confirmation | `sudo apt install`, `chmod 777`, `kill -9` |
| `rm -rf` | `deny` — blocked entirely | `rm -rf /`, `rm -rf .` |

## Programmatic Usage

```typescript
import { CommandValidator } from "./src/lib/validator";

const validator = new CommandValidator();
const result = validator.validate("rm -rf /");

console.log(result.isValid);    // false
console.log(result.action);     // "deny"
console.log(result.severity);   // "CRITICAL"
console.log(result.violations); // ["rm -rf is forbidden - use trash instead"]
```

## Testing

```bash
bun test
```

## Architecture

```
src/
├── cli.ts                 # CLI entry point (reads stdin, outputs hook decision)
├── lib/
│   ├── types.ts           # TypeScript interfaces
│   ├── security-rules.ts  # Security rules database
│   └── validator.ts       # Core validation logic
└── __tests__/
    └── validator.test.ts  # Test suite
```

## Security Logs

Blocked and allowed commands are logged to `data/security.log` (gitignored).

## Requirements

- [Bun](https://bun.sh) runtime
- Claude Code with hooks support

## License

MIT
