---
name: glab
description: Expert guidance for using the GitLab CLI (glab) to manage GitLab issues, merge requests, CI/CD pipelines, repositories, and other GitLab operations from the command line. Use this skill when the user needs to interact with GitLab resources or perform GitLab workflows.
allowed-tools: Bash, Read, Grep, Glob
---

# GitLab CLI (glab) Skill

Provides guidance for using `glab`, the official GitLab CLI, to perform GitLab operations from the terminal.

## When to Use This Skill

Invoke when the user needs to:
- Create, review, or manage merge requests
- Work with GitLab issues, incidents, or work items
- Monitor or trigger CI/CD pipelines and jobs
- Clone or manage repositories
- Manage runners, variables, releases, snippets, or tokens
- Perform any GitLab operation from the command line

## Prerequisites

Verify glab installation before executing commands:
```bash
glab --version
```

If not installed, inform the user and provide platform-specific installation guidance.

## Installation

Official binaries and installation methods are available in the GLab README.

- **Homebrew** (officially supported for macOS, Linux, WSL):
  ```bash
  brew install glab
  brew upgrade glab
  ```
- **Download binaries** from the releases page.
- **Build from source**:
  ```bash
  git clone https://gitlab.com/gitlab-org/cli.git
  make build
  make install
  ```

## Authentication Quick Start

Most glab operations require authentication:

```bash
# Interactive authentication
glab auth login

# Check authentication status
glab auth status

# For self-hosted GitLab
glab auth login --hostname gitlab.example.org

# Using a personal access token from a file
glab auth login --stdin < myaccesstoken.txt

# Using environment variables
export GITLAB_TOKEN=your-token
export GITLAB_HOST=gitlab.example.org  # for self-hosted
```

### CI Job Token Auto-login

Set `GLAB_ENABLE_CI_AUTOLOGIN=true` to enable auto-login in GitLab CI. When enabled, glab detects if it's running in a GitLab CI job (via `GITLAB_CI`) and uses predefined CI/CD variables (`CI_SERVER_FQDN`, `CI_JOB_TOKEN`, etc.) to sign in. `GITLAB_TOKEN`, `GITLAB_ACCESS_TOKEN`, and `OAUTH_TOKEN` take precedence over `CI_JOB_TOKEN`.

```bash
GLAB_ENABLE_CI_AUTOLOGIN=true glab release list -R $CI_PROJECT_PATH
```

## Core Workflows

### Creating a Merge Request

```bash
# 1. Ensure branch is pushed
git push -u origin feature-branch

# 2. Create MR
glab mr create --title "Add feature" --description "Implements X"

# With reviewers and labels
glab mr create --title "Fix bug" --reviewer=alice,bob --label="bug,urgent"

# Create draft MR
glab mr create --draft

# Create MR linked to an issue
glab mr create 123
```

### Reviewing Merge Requests

```bash
# 1. List MRs awaiting your review
glab mr list --reviewer=@me

# 2. Checkout MR locally to test
glab mr checkout <mr-number>

# 3. After testing, approve
glab mr approve <mr-number>

# 4. Add review comments
glab mr note <mr-number> -m "Please update tests"

# 5. Add a to-do item for the MR
glab mr todo <mr-number>
```

### Managing Issues

```bash
# Create issue with labels
glab issue create --title "Bug in login" --label=bug

# Link MR to issue
glab mr create --title "Fix login" --description "Closes #<issue-number>"

# List your assigned issues
glab issue list --assignee=@me

# Create a confidential issue
glab issue create --title "Security issue" --confidential
```

### Monitoring CI/CD

```bash
# Watch pipeline in progress (interactive)
glab ci view

# Check pipeline status
glab ci status

# View logs if failed
glab ci trace

# Retry failed pipeline
glab ci retry

# Lint CI config before pushing
glab ci lint

# Download job artifacts
glab job artifact <ref> <job-name> --path="./artifacts"
```

## Environment Variables

| Variable | Description |
|----------|-------------|
| `BROWSER` | Web browser to use for opening links. |
| `DEBUG` | Set to `true` to output more logging (Git commands, aliases, DNS errors). |
| `FORCE_HYPERLINKS` | Set to `true` to force hyperlinks even when not outputting to a TTY. |
| `GITLAB_CLIENT_ID` | Custom OAuth 2.0 `client_id`. Defaults to GitLab.com client ID. |
| `GITLAB_HOST` or `GL_HOST` | URL of GitLab Self-Managed or GitLab Dedicated. Defaults to `https://gitlab.com`. |
| `GITLAB_TOKEN` | Authentication token for API requests. Overrides stored credentials. |
| `GLAB_CHECK_UPDATE` | Set to `true` to force an update check. |
| `GLAB_CONFIG_DIR` | Directory path to override the global configuration location. |
| `GLAB_DEBUG_HTTP` | Set to `true` to output HTTP transport info (request/response). |
| `GLAB_ENABLE_CI_AUTOLOGIN` | Set to `true` to enable auto-login in GitLab CI. |
| `GLAB_SEND_TELEMETRY` | Set to `false` to disable telemetry. |
| `GLAMOUR_STYLE` | Markdown renderer style: `dark`, `light`, `notty`, or custom. |
| `NO_COLOR` | Set to any value to disable ANSI color output. |
| `NO_PROMPT` | Set to `true` to disable prompts. |
| `REMOTE_ALIAS` or `GIT_REMOTE_URL_VAR` | Git remote variable/alias containing the GitLab URL. |
| `VISUAL`, `EDITOR` | Editor tool for authoring text (in order of precedence). |

### Token and Environment Variable Precedence

GLab uses tokens in this order:
1. Environment variable (`GITLAB_TOKEN`)
2. Configuration file (`$HOME/.config/glab-cli/config.yml`)

## Common Patterns

### Working Outside Repository Context

When not in a Git repository, specify the repository:
```bash
glab mr list -R owner/repo
glab issue list -R owner/repo
```

### Self-Hosted GitLab

Set hostname for all commands:
```bash
export GITLAB_HOST=gitlab.example.org
# or per-command
GITLAB_HOST=gitlab.example.org glab repo clone owner/repo
```

### Automation and Scripting

Use JSON output for parsing:
```bash
glab mr list --output=json | jq '.[] | .title'
```

### Using the API Command

The `glab api` command provides direct GitLab API access:

```bash
# Basic API call
glab api projects/:id/merge_requests

# IMPORTANT: Pagination uses query parameters in URL, NOT flags
# ❌ WRONG: glab api --per-page=100 projects/:id/jobs
# ✓ CORRECT: glab api "projects/:id/jobs?per_page=100"

# Auto-fetch all pages
glab api --paginate "projects/:id/pipelines/123/jobs?per_page=100"

# POST with data
glab api --method POST projects/:id/issues --field title="Bug" --field description="Details"
```

## Configuration

Configuration levels (highest priority first):
1. `$GLAB_CONFIG_DIR/config.yml`
2. `~/.config/glab-cli/config.yml` (legacy, backward compatibility)
3. `$XDG_CONFIG_HOME/glab-cli/config.yml` (platform-specific XDG)
4. `$XDG_CONFIG_DIRS/glab-cli/config.yml` (system-wide, default `/etc/xdg`)

```bash
# Set global config
glab config set --global editor vim

# Set per-host config
glab config set editor vim --host gitlab.example.org

# Set in current repository
glab config set editor vim

# View config
glab config get
```

## Best Practices

1. **Verify authentication** before executing commands: `glab auth status`
2. **Use `--help`** to explore command options: `glab <command> --help`
3. **Link MRs to issues** using "Closes #123" in MR description
4. **Lint CI config** before pushing: `glab ci lint`
5. **Check repository context** when commands fail: `git remote -v`

## Common Commands Quick Reference

**Merge Requests:**
- `glab mr list --assignee=@me` - Your assigned MRs
- `glab mr list --reviewer=@me` - MRs for you to review
- `glab mr create` - Create new MR
- `glab mr checkout <number>` - Test MR locally
- `glab mr approve <number>` - Approve MR
- `glab mr merge <number>` - Merge approved MR

**Issues:**
- `glab issue list` - List all issues
- `glab issue create` - Create new issue
- `glab issue close <number>` - Close issue

**CI/CD:**
- `glab ci view` - Watch pipeline
- `glab ci status` - Check status
- `glab ci lint` - Validate `.gitlab-ci.yml`
- `glab ci retry` - Retry failed pipeline

**Repository:**
- `glab repo clone owner/repo` - Clone repository
- `glab repo view` - View repo details
- `glab repo fork` - Fork repository

## Complete Command List

- `glab alias` - Create command shortcuts
- `glab api` - Make authenticated API requests
- `glab attestation` - Manage artifact attestations
- `glab auth` - Authentication management
- `glab changelog` - Generate changelogs
- `glab check-update` - Check for updates
- `glab ci` - CI/CD pipeline operations
- `glab cluster` - Kubernetes cluster management
- `glab completion` - Shell completion scripts
- `glab config` - Configuration management
- `glab deploy-key` - Deploy key management
- `glab duo` - GitLab Duo AI features
- `glab gpg-key` - GPG key management
- `glab incident` - Incident management
- `glab issue` - Issue tracking
- `glab iteration` - Iteration management
- `glab job` - CI/CD job operations
- `glab label` - Label management
- `glab mcp` - Model Context Protocol server (EXPERIMENTAL)
- `glab milestone` - Milestone management
- `glab mr` - Merge request operations
- `glab opentofu` - OpenTofu/Terraform integration
- `glab release` - Release management
- `glab repo` - Repository operations
- `glab runner` - CI/CD runner management
- `glab runner-controller` - Runner controller management (EXPERIMENTAL)
- `glab schedule` - Pipeline schedule management
- `glab search` - Search across GitLab
- `glab securefile` - Secure file management
- `glab snippet` - Snippet operations
- `glab ssh-key` - SSH key management
- `glab stack` - Stacked diffs (EXPERIMENTAL)
- `glab todo` - To-do list management
- `glab token` - Access token management
- `glab user` - User operations
- `glab variable` - CI/CD variable management
- `glab version` - Show version
- `glab work-items` - Work items management (EXPERIMENTAL)

## Progressive Disclosure

For detailed command documentation, refer to:
- **references/commands-detailed.md** - Comprehensive command reference with all flags and options
- **references/quick-reference.md** - Condensed command cheat sheet
- **references/troubleshooting.md** - Detailed error scenarios and solutions

Load these references when:
- User needs specific flag or option details
- Troubleshooting authentication or connection issues
- Working with advanced features (API, schedules, variables, runners, etc.)

## Common Issues Quick Fixes

**"command not found: glab"** - Install glab or verify PATH

**"401 Unauthorized"** - Run `glab auth login`

**"404 Project Not Found"** - Verify repository name and access permissions

**"not a git repository"** - Navigate to repo or use `-R owner/repo` flag

**"source branch already has a merge request"** - Use `glab mr list` to find existing MR

For detailed troubleshooting, load **references/troubleshooting.md**.

## Notes

- glab auto-detects repository context from Git remote
- Most commands have `--web` flag to open in browser
- Use `--output=json` for scripting and automation
- Multiple GitLab accounts can be authenticated simultaneously
- Commands respect Git configuration and current repository context
- Experimental features (`mcp`, `runner-controller`, `stack`, `work-items`) are not guaranteed to be stable
