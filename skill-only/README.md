# cited-code

Claude explains a bug across four files, and you're left copy-pasting `services/serving/app/main.py:234` into cmd+P by hand. cited-code fixes that: every file, function, variable, route and config key Claude names in an answer becomes a markdown link to where it actually lives. In Claude Code's IDE integration (VS Code, JetBrains), cmd/ctrl+click jumps straight to the line.

Links are only added for locations Claude verified with a tool call in the same turn. Anything ambiguous or not written yet stays as plain `code`, so a link never points at a guess.

## Levels

| Level | What gets linked |
|---|---|
| `yolo` | Nothing. Plain backticks, plugin off. |
| `lite` | Only when you ask, or once per file/function when it's first introduced. |
| `paranoid` (default) | Every resolvable code term, first occurrence. |
| `ocd` | Every resolvable code term, every occurrence, including summary lines. |

Switch with `/cited-code:cited-code ocd` (or any level), or just say "cited-code lite" or "stop cited-code".

## What it runs and stores

This plugin is a single skill: instructions for Claude, nothing else. It runs no scripts or hooks, makes no network calls and collects no data. Its only footprint is one text file, `<project>/.claude/.cited-code-level`, which Claude writes when you switch levels. Add it to `.gitignore`; it's a personal preference, not a team setting.

## Source

[github.com/BalaMithran/cited-code](https://github.com/BalaMithran/cited-code). MIT licensed.
