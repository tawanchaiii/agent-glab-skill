# GitLab CLI (glab) Agent Skill

An agent skill that provides expert guidance for using the GitLab CLI (`glab`) to manage GitLab resources directly from the command line.

## Overview

This skill enables AI agents to effectively assist with GitLab workflows using the official `glab` CLI tool. It provides detailed knowledge about GitLab operations including merge requests, issues, CI/CD pipelines, repository management, and more.

## What This Skill Provides

- **Core workflows**: Common GitLab operations (MRs, issues, CI/CD, repos)
- **Authentication guidance**: Quick setup for GitLab.com and self-hosted instances
- **Best practices**: When and how to use glab effectively
- **Progressive disclosure**: Concise core instructions with detailed references loaded as needed
- **Comprehensive references**: Detailed command docs, troubleshooting, and quick reference guides

## Installation

### Installing the Skill

This skill is installed in your `.agents/skills/` directory, and your agent client accesses it via a symbolic link or natively if supported.

#### Step 1: Clone into `.agents/skills/`

```bash
# Create the skills directory if it doesn't exist
mkdir -p ~/.agents/skills

# Clone the repository
git clone https://github.com/tawanchaiii/agent-glab-skill.git ~/.agents/skills/glab
```

#### Step 2: Create a symbolic link for your agent client (if needed)

If your agent client does not natively scan `~/.agents/skills/`, create a symbolic link from its skills directory to the `.agents/skills/` location. Below are examples for common clients:

**Claude Code:**
```bash
# For project-specific installation
mkdir -p .claude/skills
ln -s ~/.agents/skills/glab .claude/skills/glab

# For personal/global installation
mkdir -p ~/.claude/skills
ln -s ~/.agents/skills/glab ~/.claude/skills/glab
```

After installation, your directory structure will be:
```
~/.agents/skills/glab/                # Source of truth
├── SKILL.md                          # Core skill (~200 lines, loaded when skill invoked)
├── references/                       # Detailed docs (loaded only as needed)
│   ├── commands-detailed.md          # Comprehensive command reference
│   ├── quick-reference.md            # Command cheat sheet
│   └── troubleshooting.md            # Detailed error scenarios
├── README.md
├── CONTRIBUTING.md
├── CHANGELOG.md
└── LICENSE

.claude/skills/glab -> ~/.agents/skills/glab/   # Symbolic link example
```

#### Why `.agents/skills/`?

The `~/.agents/skills/` path is a widely-adopted convention for **cross-client skill sharing** across multiple AI agent platforms. While each client has its own native skills directory (e.g., `~/.claude/skills/` for Claude Code, `~/.codex/skills/` for OpenAI Codex), installing skills in `~/.agents/skills/` makes them automatically discoverable by any compliant agent.

Agents and platforms that scan `~/.agents/skills/` include:

| Platform | Discovery Path | Reference |
|----------|---------------|-----------|
| **OpenAI Codex** | `~/.agents/skills/` (recursive) | [OpenAI Codex Docs](https://developers.openai.com/codex/skills/create-skill) |
| **VS Code / GitHub Copilot** | `~/.agents/skills/` | [VS Code Agent Skills](https://code.visualstudio.com/docs/copilot/customization/agent-skills) |
| **Docker Agent** | `~/.agents/skills/` (recursive) | [Docker Agent Skills](https://docker.github.io/docker-agent/features/skills/) |
| **fast-agent** | `.agents/skills/` | [fast-agent Docs](https://fast-agent.ai/agents/skills/) |
| **Agent Skills Spec** | `.agents/skills/` | [agentskills.io](https://agentskills.io/client-implementation/adding-skills-support) |

By installing into `~/.agents/skills/` and symlinking to your agent client's directory (if needed), the skill remains available across multiple agents while each gets seamless access via its native path.

### Installing glab CLI

Before using this skill, ensure `glab` is installed on your system:

**macOS:**
```bash
brew install glab
```

**Linux:**
```bash
# Debian/Ubuntu
sudo apt install glab

# Fedora/RHEL
sudo dnf install glab

# Arch Linux
sudo pacman -S glab
```

**Windows:**
```powershell
# Using Chocolatey
choco install glab

# Using Scoop
scoop install glab
```

**From source:**
```bash
go install gitlab.com/gitlab-org/cli/cmd/glab@latest
```

For more installation options, visit: https://gitlab.com/gitlab-org/cli

## Usage

Once installed, your agent will automatically detect when you need GitLab CLI assistance and can invoke this skill. You can also explicitly invoke it:

```
@agent using the glab skill, help me create a merge request
```

Or simply ask your agent to perform GitLab operations:

```
Can you list my open merge requests?
Create an issue for the bug we just found
Show me the status of the CI pipeline
```

## Skill Architecture

This skill follows the **progressive disclosure design principle** for optimal performance:

### Three-Level Context Loading

1. **SKILL.md frontmatter** (~50 chars) - Loaded first for skill discovery and invocation
2. **SKILL.md body** (~200 lines) - Core workflows and patterns loaded when skill is invoked
3. **references/** folder - Detailed documentation loaded into context only as needed

### SKILL.md (Core Instructions)
The main skill file is concise and focused on:
- When to use glab for different tasks
- Essential authentication setup
- Common workflow patterns (not exhaustive command lists)
- Best practices and quick fixes
- References to detailed documentation

**Why it's concise:** Loads quickly when invoked, providing immediate guidance without overwhelming context.

### references/ (Detailed Documentation)

**commands-detailed.md** - Load when:
- User needs specific flag or option details
- Working with advanced commands (API, variables, schedules)
- Need comprehensive command examples

**troubleshooting.md** - Load when:
- Encountering authentication or connection errors
- Debugging CI/CD pipeline issues
- Need detailed error scenarios and solutions

**quick-reference.md** - Load when:
- User wants a command cheat sheet
- Quick lookup of common flags and patterns

### Tool Restrictions
The skill is configured with `allowed-tools: Bash, Read, Grep, Glob` to ensure the agent can:
- Execute glab commands via Bash
- Read configuration and reference files as needed
- Search for relevant files and patterns
- Work within the repository context

## Skill Features

### Workflow-First Approach

Rather than memorizing commands, the skill teaches:
- **Creating merge requests** with reviewers and labels
- **Reviewing code** by checking out MRs locally
- **Managing issues** and linking them to MRs
- **Monitoring CI/CD** pipelines and handling failures

### Comprehensive Command Coverage

30+ glab commands documented across:
- Merge Requests, Issues, CI/CD Pipelines
- Repositories, API access, Labels, Releases
- Snippets, Users, Variables, SSH Keys
- And more (see references/commands-detailed.md)

### Context-Aware Assistance

The skill helps the agent:
- Detect when authentication is needed
- Identify repository context issues
- Suggest appropriate flags and options
- Load detailed docs only when necessary

### Self-Hosted GitLab Support

Full support for GitLab.com and self-hosted instances with environment variable configuration and multi-instance authentication.

## Examples

After installation, your agent can help with tasks like:

**Creating a merge request:**
```
Create a merge request for my current branch with the title "Fix login bug" and assign it to reviewers alice and bob
```

**Reviewing merge requests:**
```
Show me all merge requests where I'm assigned as a reviewer
```

**Managing CI/CD:**
```
Watch the current pipeline and let me know if it passes
```

**Working with issues:**
```
Create a bug issue titled "API timeout" with high priority label
```

## Configuration

The skill automatically adapts to:
- Current repository context
- Authenticated GitLab instances
- Self-hosted GitLab via GITLAB_HOST environment variable
- Multiple authentication profiles

## Contributing

This skill is designed to be comprehensive and up-to-date. If you find commands or workflows that should be added, please contribute:

1. Fork the repository: `https://github.com/tawanchaiii/agent-glab-skill.git`
2. Test your additions with actual glab usage
3. Follow the imperative/infinitive writing style established in SKILL.md
4. Include practical examples
5. Update this README if adding major new sections
6. Submit a pull request

## Requirements

- An AI agent client with Skills support (e.g., Claude Code, OpenAI Codex, GitHub Copilot)
- glab CLI tool installed and in PATH
- Authenticated GitLab account (via `glab auth login`)
- Git repository context for repository-specific operations

## Troubleshooting

If your agent doesn't recognize the skill:
1. Verify the source is in `~/.agents/skills/glab/`
2. Verify your agent's skills directory has access (via symlink or native scan):
   ```bash
   # For Claude Code
   ls -la .claude/skills/glab
   ls -la ~/.claude/skills/glab

   # For OpenAI Codex
   ls -la ~/.codex/skills/glab
   ```
3. Ensure SKILL.md exists and has valid YAML frontmatter
4. Restart your agent client if necessary

If glab commands fail:
1. Verify installation: `glab --version`
2. Check authentication: `glab auth status`
3. Ensure you're in a Git repository or use `-R owner/repo` flag

## Resources

- **glab Official Repository**: https://gitlab.com/gitlab-org/cli
- **GitLab CLI Documentation**: https://docs.gitlab.com/cli/
- **Claude Code Skills**: https://docs.claude.com/en/docs/claude-code/skills

## License

This skill is provided as a community resource for AI agent users working with GitLab.

## Version

Version: 1.1.0-v19.0
Last Updated: April 2026
Compatible with: glab v1.93.0+
