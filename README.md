# Commit Wizard Registry

> A curated collection of conventional commit standards for the [Commit Wizard](https://github.com/kitechsoftware/commit-wizard) CLI tool.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Overview

This registry provides reusable, pre-configured commit standards that integrate seamlessly with Commit Wizard. Each convention is defined in TOML format and can be referenced in your project's `.cwizard.toml` configuration.

**Key Features:**

- Multiple conventions to choose from
- Optional emoji support for visual commit messages
- Semantic versioning integration
- Backward compatible
- Easy to customize and extend

## Table of Contents

- [Quick Start](#quick-start)
- [Available Conventions](#available-conventions)
- [Installation](#installation)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

---

## Quick Start

**Using the Angular convention:**

```bash
cw --registry=https://github.com/kitechsoftware/commit-wizard-registry.git --registry-section=angular commit
```

**Or configure in `.cwizard.toml`:**

```toml
[registry]
use = "angular"

[registries.angular]
url = "https://github.com/kitechsoftware/commit-wizard-registry.git"
section = "angular"
```

## Available Conventions

### Minimal

**Recommended for:** Simple projects, learning, or environments requiring minimal overhead.

A lean, focused convention with only the essential commit types: `feat` and `fix`.

**Types:**

- `feat` — A new feature
- `fix` — A bug fix

**Example:**

```sh
feat: add passkey login
fix: resolve token parsing bug
```

**Configuration:** `minimal/config.toml`

- Emoji support: **Enabled by default**
- Subject max length: 72 characters

### Angular

**Recommended for:** Large projects, teams, Angular/TypeScript ecosystems.

An industry-standard convention with 9 commit types following [Angular's conventions](https://github.com/angular/angular/blob/master/CONTRIBUTING.md#commit).

**Types:**

- `feat` — A new feature
- `fix` — A bug fix
- `docs` — Documentation changes
- `style` — Formatting and style changes (no behavior change)
- `refactor` — Code refactoring (no behavior change)
- `perf` — Performance improvements
- `test` — Tests added or updated
- `chore` — Maintenance tasks, dependency updates
- `ci` — CI/CD configuration changes

**Example:**

```sh
feat(auth): add passkey login
fix(api): validate payload schema
docs(readme): update installation guide
```

**Configuration:** `angular/config.toml`

- Emoji support: **Disabled by default**
- Subject max length: 100 characters
- Optional scope support

### Gitmoji

**Recommended for:** Teams that want visual commit history with emoji prefixes.

An Angular-style convention enhanced with emoji support for visually distinct commit types.

**Types:**

- `✨ feat` — New feature
- `🐛 fix` — Bug fix
- `📚 docs` — Documentation
- `🎨 style` — Formatting and style
- `♻️ refactor` — Refactoring
- `⚡ perf` — Performance
- `✅ test` — Tests
- `🔧 chore` — Maintenance
- `🔧 ci` — CI/CD changes

**Example:**

```sh
✨ feat(auth): add passkeys
🐛 fix(api): validate payload
📚 docs(readme): improve examples
```

**Configuration:** `gitmoji/config.toml`

- Emoji support: **Enabled by default**
- Subject max length: 100 characters

## Installation

### For Commit Wizard Users

No installation needed! Simply reference this registry in your project configuration (see [Usage](#usage)).

### To Contribute

Clone the repository:

```bash
git clone https://github.com/kitechsoftware/commit-wizard-registry.git
cd registry
```

## Usage

### Via CLI

Use any convention directly from the command line:

```bash
# Angular convention
cw --registry=https://github.com/kitechsoftware/commit-wizard-registry.git --registry-section=angular commit

# Minimal convention
cw --registry=https://github.com/kitechsoftware/commit-wizard-registry.git --registry-section=minimal commit

# Gitmoji convention
cw --registry=https://github.com/kitechsoftware/commit-wizard-registry.git --registry-section=gitmoji commit
```

### Via Configuration File (Recommended)

Create a `.cwizard.toml` (or `cwizard.toml`) file in your project root:

> This is also supported in a global configuration file for user-level defaults.

**Single Registry:**

```toml
[registry]
use = "angular"

[registries.angular]
url = "https://github.com/kitechsoftware/commit-wizard-registry.git"
section = "angular"
```

**Multiple Registries:**

```toml
[registry]
use = "angular"

[registries.minimal]
url = "https://github.com/kitechsoftware/commit-wizard-registry.git"
section = "minimal"

[registries.angular]
url = "https://github.com/kitechsoftware/commit-wizard-registry.git"
section = "angular"

[registries.gitmoji]
url = "https://github.com/kitechsoftware/commit-wizard-registry.git"
section = "gitmoji"
```

Switch between conventions by changing the `use` field:

```toml
[registry]
use = "minimal"  # Switch to minimal convention
```

## Creating a Custom Convention

To create your own convention:

1. Create a new directory: `my-convention/`
2. Add `config.toml` with your commit types
3. (Optional) Add `rules.toml` for validation rules
4. Reference in your project configuration

**Example structure:**

```sh
my-convention/
├── config.toml
└── rules.toml (optional)
```

See existing conventions for templates and reference implementations.

## Contributing

We welcome contributions! To add a new convention or improve existing ones:

1. Fork the repository
2. Create a feature branch (`git checkout -b feat/my-convention`)
3. Add your convention directory with properly formatted TOML
4. Update `README.md` if adding a new convention
5. Submit a pull request

**Guidelines:**

- Follow the TOML formatting of existing conventions
- Include clear descriptions for each commit type
- Test your convention works with Commit Wizard
- Include changelog references for context

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

## Related Projects

- [Commit Wizard](https://github.com/kitechsoftware/commit-wizard) — The main CLI tool
- [Conventional Commits](https://www.conventionalcommits.org/) — Specification

- Only one registry is active at runtime.
- Multiple entries may point to the same repository using different sections.
- Pin `ref` to a tag for reproducible builds.
- Registries can be upgraded by changing `ref`.
