# claude-guards

Small [Claude Code](https://code.claude.com) plugins that save usage and catch common agent mistakes. All need `python3`.

| Plugin | What it does |
|---|---|
| [usage-brake](https://github.com/LeonTab-3/usage-brake) | Saves your Claude Code usage limit: caps subagents per prompt and blocks reading huge or generated files in full. |
| [loop-breaker](https://github.com/LeonTab-3/loop-breaker) | Stops Claude Code from re-running the same failing command over and over. |
| [no-stubs](https://github.com/LeonTab-3/no-stubs) | Blocks Claude from replacing real code with '// ... rest of code unchanged' placeholders. |
| [env-drift](https://github.com/LeonTab-3/env-drift) | Warns when Claude adds an environment variable that is missing from .env.example. |
| [paper-guard](https://github.com/LeonTab-3/paper-guard) | Catches Minecraft Paper/Spigot threading mistakes right after Claude writes the Java code. |

## Install
```
/plugin marketplace add LeonTab-3/claude-guards
/plugin install usage-brake@claude-guards
```
Swap `usage-brake` for any name in the table.

These plugins are new. They have unit tests but little real-world use, so bug reports are welcome.
