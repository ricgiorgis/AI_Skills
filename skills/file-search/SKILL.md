---
name: file-search
description: This skill should be used when agents need to search codebases for text patterns or structural code patterns. Provides fast search using ripgrep for text and ast-grep for syntax-aware code search.
license: MIT
---

# File Search Skill

Search code efficiently using ripgrep for text patterns and ast-grep for structural code patterns.

## Purpose

The file-search skill provides access to two powerful search tools:

1. **ripgrep (rg)**: Ultra-fast text search with regex support for finding strings, patterns, and text matches
2. **ast-grep (sg)**: Syntax-aware structural search for finding code patterns based on abstract syntax trees

Use these tools to understand codebases, find usage patterns, analyze impact of changes, and locate specific code constructs. Both tools are significantly faster than traditional `grep` or `find` commands.

## When to Use This Skill

Use the file-search skill when:

- Understanding a new codebase (finding entry points, key classes)
- Finding all usages of a function, class, or variable before refactoring
- Locating specific code patterns (error handling, API calls, etc.)
- Searching for security issues (hardcoded credentials, SQL queries, eval usage)
- Analyzing dependencies and imports
- Finding TODOs, FIXMEs, or code comments

Choose **ripgrep** for:
- Text-based searches (strings, comments, variable names)
- Fast, simple pattern matching across many files
- When the exact code structure doesn't matter

Choose **ast-grep** for:
- Structural code searches (function signatures, class definitions)
- Syntax-aware matching (understanding code semantics)
- Complex refactoring (finding specific code patterns)

## Invoking Search Tools

Use the shell or execute_command tool to run ripgrep and ast-grep:

```bash
# Using ripgrep
rg 'pattern' --type py src/

# Using ast-grep
sg --pattern 'class $NAME { $$$ }' --lang python
```

Both tools should be available in the environment (install with brew install ripgrep ast-grep on macOS if needed).

## Targeting Your Searches

**CRITICAL**: Always start with targeted, narrow searches to avoid overwhelming results. Getting thousands of matches makes analysis impossible and wastes tokens.

These strategies apply to **both ripgrep and ast-grep**.

### Scope-Limiting Strategies

1. **Specify File Types/Languages**: Always filter by language
2. **Target Specific Directories**: Search in likely locations first
3. **Use Specific Patterns**: Make patterns as specific as possible
4. **Limit Result Count**: Use head to cap results

### Progressive Search Refinement

When exploring unfamiliar code, use this workflow:

1. Count matches to assess scope
2. If too many results, add more filters
3. Show limited results to inspect
4. Once confirmed, get full results or target further

### When You Get Too Many Results

If a search returns hundreds of matches:

1. **Add file type/language filters**
2. **Narrow directory scope**
3. **Make pattern more specific**
4. **Use word boundaries**
5. **Pipe to head**
6. **Exclude test files**

## How to Use

### Ripgrep (rg)

```bash
# Basic text search
rg "pattern" --type py --type js

# Common flags
-i              # Case-insensitive
-w              # Match whole words only
-l              # Show only filenames
-n              # Show line numbers
-C 3            # Show 3 lines of context
--count         # Count matches per file
--glob '!dir'   # Exclude directory
```

### AST-Grep (sg)

```bash
# Structural code search
sg --pattern 'function $NAME($$$) { $$$ }' --lang js

# Metavariables
$VAR     # Matches single AST node
$$$      # Matches zero or more nodes
```

## Common Search Patterns

```bash
# Security issues
rg -i "password\\s*=\\s*['\\\"]" --type py
rg "\\beval\\(" --type js

# TODOs and comments
rg "TODO|FIXME|HACK"

# Code structures
sg --pattern 'class $NAME { $$$ }' --lang python
```

## Best Practices

1. **Start Narrow, Then Broaden**: Use specific patterns, file types, and directory scope from the start
2. **Count Before Viewing**: Use `--count` or `| head -N` to preview result volume
3. **Always Specify File Types**: Use `--type` (rg) or `--lang` (sg) to filter by language
4. **Exclude Common Noise**: Add `--glob '!{node_modules,venv,.git,dist,build}'` habitually
5. **Combine Tools**: Use `rg` for text patterns, `sg` for structural code patterns

## Troubleshooting

- **No matches found**: Check file type filters, try `-i` for case-insensitive, search partial pattern first
- **Too slow**: Exclude directories with `--glob`, limit file types with `--type`, narrow search path
- **AST-grep issues**: Verify `--lang` is correct, try simpler pattern, use `rg` to verify code exists

## Resources

- [Ripgrep docs](https://github.com/BurntSushi/ripgrep)
- [AST-grep docs](https://ast-grep.github.io/)
