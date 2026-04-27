# Changelog

All notable changes to the glab skill for Claude Code will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2025-11-05

### Added
- Initial release of the glab skill for Claude Code
- Comprehensive SKILL.md with detailed command documentation
- Coverage of core glab commands:
  - Authentication (`glab auth`)
  - Merge Requests (`glab mr`)
  - Issues (`glab issue`)
  - CI/CD (`glab ci`, `glab pipeline`)
  - Repository operations (`glab repo`)
  - API access (`glab api`)
  - Labels, Releases, Snippets, Users
- Common workflow patterns:
  - Feature branch and MR workflow
  - Code review process
  - CI/CD pipeline monitoring
  - Issue tracking and linking
- Best practices and troubleshooting guidance
- Quick reference guide in `references/quick-reference.md`
- Comprehensive README.md with installation and usage instructions
- CONTRIBUTING.md with contribution guidelines
- MIT License
- .gitignore for common development artifacts

### Features
- Tool restrictions (`allowed-tools: Bash, Read, Grep, Glob`)
- Support for both GitLab.com and self-hosted instances
- Environment variable configuration (GITLAB_TOKEN, GITLAB_HOST)
- Multi-instance authentication support
- 30+ documented glab commands
- Real-world usage examples throughout

### Documentation
- Complete command reference with examples
- Common flags and options explained
- Project context detection guidance
- Configuration management instructions
- Error messages and solutions

## [1.1.0] - 2025-11-06

### Changed - Progressive Disclosure Refactoring

**Major restructuring following Claude Code Skills best practices:**

- **SKILL.md reduced from 471 to 203 lines** - Now focused on core workflows and patterns
- **Implemented three-level context loading:**
  1. SKILL.md frontmatter for discovery
  2. SKILL.md body for core workflows (loaded when invoked)
  3. references/ folder for detailed docs (loaded only as needed)

### Added
- **references/commands-detailed.md** (610 lines) - Comprehensive command reference with all flags and options
- **references/troubleshooting.md** (669 lines) - Detailed error scenarios, causes, and solutions

### Improved
- **SKILL.md** now workflow-first, teaching WHEN and HOW to use glab
- **README** now explains progressive disclosure architecture
- **references/quick-reference.md** remains as condensed cheat sheet (145 lines)

### Why This Matters
- **Faster skill invocation** - Smaller initial context load
- **Better performance** - Claude loads detailed docs only when needed
- **Clearer guidance** - Workflows over command memorization
- **Scalable architecture** - Easy to add more detailed references

### Migration Notes
Users should re-pull or re-clone the skill to get the new structure:
```bash
cd ~/.claude/skills/glab && git pull
# or
rm -rf ~/.claude/skills/glab && git clone <repo> ~/.claude/skills/glab
```

## [1.1.0-v19.0] - 2026-04-27

### Added
- **New commands documented** (synced from official glab docs):
  - `glab job` — CI/CD job artifact downloads
  - `glab runner` / `glab runner-controller` — Runner management (controller is EXPERIMENTAL)
  - `glab todo` — To-do list management
  - `glab work-items` — Work items management (EXPERIMENTAL)
  - `glab stack` — Stacked diffs workflow (EXPERIMENTAL)
  - `glab mcp` — Model Context Protocol server (EXPERIMENTAL)
  - `glab attestation` — Artifact attestation management
  - `glab gpg-key` — GPG key management
  - `glab incident` — Incident management
  - `glab token` — Access token management
  - `glab opentofu` — OpenTofu/Terraform integration
- **CI Job Token auto-login** — `GLAB_ENABLE_CI_AUTOLOGIN` env var and workflow
- **Complete environment variables table** in SKILL.md (18 vars) with descriptions
- **Token and environment variable precedence** documentation
- **Configuration levels and search order** — XDG Base Directory, legacy, per-host, and system-wide config
- **TLS/CA certificate configuration** — `skip_tls_verify` and `ca_cert` options
- **Self-hosted GitLab default host** — `glab config set -g host` guidance

### Changed
- **README.md completely rewritten**:
  - Installation now uses `~/.agents/skills/` as the source of truth with symbolic links to agent-specific directories
  - Documents cross-client interoperability (Claude Code, OpenAI Codex, GitHub Copilot, Docker Agent, fast-agent)
  - Generalized all language from "Claude Code" to "AI agent" for cross-platform compatibility
- **SKILL.md synced with official GitLab CLI docs**:
  - Corrected `glab pipeline ci view` to `glab ci view`
  - Added `glab mr todo` workflow
  - Added confidential issue creation
  - Added draft MR creation
  - Added installation section with Homebrew and build-from-source
- **commands-detailed.md expanded** with new command sections and corrected `--repo` flag format
- **troubleshooting.md updated** with CI auto-login fixes, TLS/SSL solutions, and XDG config location guidance
- **quick-reference.md updated** with corrected commands and new quick entries

### Removed
- Claude Code-specific framing in README (now generic agent skill)

## [Unreleased]

### Planned
- Additional examples for advanced workflows
- More coverage of `glab duo` AI features
- Enterprise GitLab feature documentation
- Integration patterns with CI/CD tools
- Scripts for common operations

## Notes

- This skill is based on glab v1.93.0+ command structure
- Compatible with any AI agent client supporting the Agent Skills specification
- Designed following progressive disclosure principles
- Written in imperative/infinitive style as per agent best practices

---

For the complete list of changes, see the [commit history](../../commits/main).
