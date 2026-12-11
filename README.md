# Lyngbak Agent Skills

[![License](https://img.shields.io/badge/License-BSD_3--Clause-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.3.5-green.svg)](CHANGELOG.md)

Agent skills for [Lyngbak](https://lyngbak.com) (formerly Miget) - the agentic infrastructure cloud, where developers and their coding agents deploy and manage applications, databases, and services.

## Getting Started

This repository provides agent skills following the [Agent Skills Open Standard](https://agentskills.io/home). Agent skills give AI coding assistants (Claude Code, Cursor, Windsurf, etc.) the context they need to work with the Lyngbak API effectively.

### Install the skills

```bash
npx skills add lyngbak-cloud/agent-skills
```

### Available skills

- **lyngbak-api** (formerly `miget-api`) - Deploy and manage apps, databases, buckets, and services on Lyngbak. Covers authentication, resource provisioning, deployments, addons, domains, environment variables, and all API endpoints.

### Authentication

Before using the skill, set up your Lyngbak API token:

1. Sign in at [app.lyngbak.com](https://app.lyngbak.com)
2. Go to **My Account > [API Tokens](https://app.lyngbak.com/my_account#api_tokens)**
3. Create a new token (it starts with `lyngbak_live_`; a token created before the rename starts with `miget_live_` and keeps working)
4. Export it in your shell:

```bash
export LYNGBAK_API_TOKEN="lyngbak_live_xxxxxxxxxxxxx"
```

The agent will automatically detect the token from your environment. A token already stored as `MIGET_API_TOKEN` keeps working. For persistent setup, add the export to your `~/.zshrc` or `~/.bashrc`.

### Usage

Once installed, your AI coding assistant will automatically discover the skill and use it when working with Lyngbak. No additional configuration is needed.

### Prompt examples

- "Create a new project on Lyngbak and deploy my Node.js app"
- "Set up a PostgreSQL database as an addon for my app"
- "Configure a custom domain for my Lyngbak app"
- "Show me all apps deployed in my workspace"
- "Create an S3-compatible bucket on Lyngbak and get the credentials"
- "Set environment variables for my production app"
- "Deploy my app from a GitHub repository"

## Contributing

We welcome contributions! Please read our [Contributing Guide](CONTRIBUTING.md) and [Code of Conduct](CODE_OF_CONDUCT.md) before getting started.

## License

This project is licensed under the [BSD 3-Clause License](LICENSE).
