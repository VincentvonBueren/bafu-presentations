---
title: mise — one tool to rule your dev environment
theme:
  name: dark
options:
  end_slide_shorthand: true
---

# mise

### One tool to rule your dev environment

_Stop fighting version managers._

---

## The Problem

Every project has different requirements:

- Python **3.10** here, **3.12** there
- Node **18** for the legacy app, **22** for the new one
- Go **1.21** pinned in CI — but what about locally?

<!-- pause -->

And then someone runs the wrong version and spends an afternoon debugging why _it works on my machine_.

---

## The Old Answer: Language-specific Managers

```bash
# Managing Node
nvm install 20
nvm use 20

# Managing Python
pyenv install 3.12.0
pyenv local 3.12.0

# Managing Go
# ... download tarball? goenv? hope for the best?
```

<!-- pause -->

**The result:** 3+ separate tools, each with their own config file, shell hooks, and maintenance burden.

---

## Enter `mise`

`mise` is a **polyglot tool version manager** — one tool for all runtimes.

- Written in Rust — fast
- Drop-in replacement for `asdf`
- Manages **tools**, **env vars**, and **tasks** from a single `.mise.toml`
- Actively maintained, growing ecosystem

```bash
mise install node@22
mise install python@3.12
mise install go@1.24
```

---

## `.mise.toml` — The Config File

Each project gets a `.mise.toml` checked into git:

```toml
[tools]
node = "22"
python = "3.12"
go = "1.24"
terraform = "1.9"
awscli = "latest"

[env]
AWS_PROFILE = "bafu-dev"
ENVIRONMENT = "dev"

[tasks.test]
run = "pytest tests/"

[tasks.lint]
run = "golangci-lint run ./..."
```

<!-- pause -->

One file. Declarative. Version-controlled.

---

## How It Works

```bash
# Clone a repo
git clone git@github.com:bafu/some-service.git
cd some-service

# Install everything declared in .mise.toml
mise install
```

<!-- pause -->

```
mise node@22.14.0 ✓ installed
mise python@3.12.4 ✓ installed  
mise go@1.24.2    ✓ installed
```

<!-- pause -->

```bash
# Tools are now active in this directory
node --version  # v22.14.0
python --version  # Python 3.12.4
```

---

## Automatic Version Switching

`mise` activates the right versions based on your current directory — no manual `use` commands.

```
~/dev/
├── legacy-api/      # .mise.toml → node 18, python 3.10
│   └── ...
└── new-service/     # .mise.toml → node 22, python 3.12
    └── ...
```

```bash
cd ~/dev/legacy-api && node --version   # v18.20.0
cd ~/dev/new-service && node --version  # v22.14.0
```

Works via a shell hook added to your `.zshrc` / `.bashrc`.

---

## mise vs asdf

`mise` was designed as a faster, more ergonomic `asdf` replacement.

| | `asdf` | `mise` |
|---|---|---|
| Config file | `.tool-versions` | `.mise.toml` |
| Performance | Slow (shell-based) | Fast (Rust) |
| Env var mgmt | ❌ | ✓ |
| Task runner | ❌ | ✓ |
| Plugin compat | ✓ asdf plugins | ✓ asdf plugins + more |
| `.tool-versions` compat | native | ✓ reads it |

<!-- pause -->

If you're already on `asdf`, your `.tool-versions` files work with `mise` out of the box.

---

## mise vs direnv

`direnv` loads environment variables when you `cd` into a directory.

`mise` does the same — and more:

```toml
# .mise.toml
[env]
DATABASE_URL = "postgres://localhost/mydb"
AWS_PROFILE = "bafu-dev"
_.path = ["./bin", "./scripts"]   # extend $PATH per-project
```

<!-- pause -->

You can still use `direnv` alongside `mise`, but for most cases `mise` makes it redundant.

---

## mise vs devbox

`devbox` (powered by Nix) gives you **fully isolated, reproducible environments** — like a lightweight container per project.

| | `devbox` | `mise` |
|---|---|---|
| Isolation | Full Nix environment | PATH-based shims |
| Reproducibility | Extremely high | High (version-pinned) |
| Setup overhead | High (Nix store, daemon) | Low (binary install) |
| Learning curve | Steep | Gentle |
| CI integration | Complex | Simple |
| Windows/Linux/Mac | Good | Excellent |

<!-- pause -->

**When to choose what:**
- `devbox` if you need hermetic isolation (conflicting system libs, NixOS teams)
- `mise` for the vast majority of our day-to-day tooling needs

---

## Why mise for our Team

**Onboarding:**
```bash
git clone <repo>
cd <repo>
mise install   # done
```
New devs are productive in minutes, not hours.

<!-- pause -->

**Consistency:**
Versions are declared in the repo. CI and local dev use the same tool versions.

<!-- pause -->

**CI Integration:**
```yaml
# GitHub Actions
- uses: jdx/mise-action@v2
```
Same `.mise.toml` your local dev uses — no drift.

---

## Task Runner

`mise` has a built-in task runner that replaces simple `Makefile` usage:

```toml
[tasks.dev]
run = "python -m uvicorn app:main --reload"

[tasks.test]
run = "pytest tests/ -v"
depends = ["lint"]

[tasks.lint]
run = ["ruff check .", "mypy src/"]
```

```bash
mise run dev
mise run test
mise run lint
```

<!-- pause -->

Tasks are also discoverable via `mise tasks` and have tab-completion.

---

## Getting Started

**Install:**
```bash
curl https://mise.run | sh
# or
brew install mise
```

**Activate (add to .zshrc):**
```bash
eval "$(mise activate zsh)"
```

**Add to a project:**
```bash
cd your-project
mise use node@22
mise use python@3.12
# creates/updates .mise.toml
git add .mise.toml
```

---

## Demo

```bash
# 1. Check current tool versions
mise ls

# 2. Install a new tool
mise use node@22

# 3. See .mise.toml was updated
cat .mise.toml

# 4. Check active versions
mise current

# 5. Run a task
mise run test

# 6. See all configured tasks
mise tasks
```

---

## Summary

- **One tool** for all runtime version management
- **`.mise.toml`** in git = reproducible environments for the whole team
- **Replaces**: `nvm`, `pyenv`, `goenv`, `asdf`, `direnv` (for most uses)
- **Simpler than devbox**, sufficient for our workloads
- **CI-ready** out of the box

```
mise install && you're done.
```

---

## Links

- Docs: `mise.jdx.dev`
- GitHub: `github.com/jdx/mise`
- GitHub Action: `github.com/jdx/mise-action`
- Plugin registry: `mise.jdx.dev/plugins.html`
