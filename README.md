# pre-commit-hook-nocommit

A pre-commit hook that blocks commits when files contain the `!nocommit` keyword.

```python
DATABASE_PASSWORD = "admin123"  # !nocommit
API_KEY = "sk-live-secret-key-here"  # !nocommit
PRODUCTION_MODE = False  # !nocommit
```

**This hook will block your commit and save you from disaster.**

- [pre-commit-hook-nocommit](#pre-commit-hook-nocommit)
  - [What does it do?](#what-does-it-do)
  - [Why use it?](#why-use-it)
  - [Installation](#installation)
    - [As a remote repository](#as-a-remote-repository)
    - [As a local hook](#as-a-local-hook)
  - [Usage](#usage)
  - [Example Output](#example-output)
  - [License](#license)


## What does it do?

This hook scans all files being committed and blocks the commit if it finds any line containing `!nocommit`. This helps prevent accidentally committing temporary debugging code or test values that should never reach production.

## Why use it?

When debugging or creating a new feature, you might temporarily change default values or add test code that should never go to production. By adding a `!nocommit` comment next to the modification at the moment you make it, you create a safety net that prevents forgetting to remove it before committing.

## Installation

### As a remote repository

Add this to your `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/ezalos/nocommit
    rev: v1.0.0  # Use the tag or branch you want
    hooks:
      - id: check-nocommit
```

### As a local hook

If you want to use it locally in your repository, add this to your `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: local
    hooks:
      - id: check-nocommit
        name: Check for !nocommit
        entry: check_nocommit.sh
        language: script
        files: .*
```

Then install the hooks:

```bash
pre-commit install
```

## Usage

Simply add `!nocommit` anywhere in a line of code you don't want to commit:

```python
# Example: Temporary debug value
DEBUG_MODE = True  # !nocommit

# Example: Test configuration
API_URL = "http://localhost:8000"  # !nocommit
```

When you try to commit files containing `!nocommit`, the hook will block the commit and show you exactly where the keyword was found.

## Example Output

```
ERROR '!nocommit' found: src/config.py:42 line content: DEBUG_MODE = True  # !nocommit
```

## License

MIT
