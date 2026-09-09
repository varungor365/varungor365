# Varun Ruhella

**Cybersecurity engineer building secure systems, defensive developer tools, and applied research prototypes.**

I work across application defense, privacy-preserving software, low-level systems, software supply-chain security, and reliable AI-assisted development. My public repositories favor **small, reviewable changes**, **secure defaults**, **reproducible tests**, and **honest limitations**.

[![GitHub](https://img.shields.io/badge/GitHub-varungor365-181717?style=flat-square&logo=github)](https://github.com/varungor365) [![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/varungor365) [![Email](https://img.shields.io/badge/Email-Contact-5B5B5B?style=flat-square&logo=protonmail)](mailto:varungor365@protonmail.com)

## Start here: practical developer tools

| You want to… | Start with | What it does |
|---|---|---|
| Diagnose a broken local project | [workspace-doctor](https://github.com/varungor365/workspace-doctor) | Read-only checks for Python, Node.js, and Docker setup problems. |
| Inspect environment files safely | [envsafe](https://github.com/varungor365/envsafe) | Validates and redacts `.env` files without printing secret values. |
| Catch breaking API changes | [openapi-guard](https://github.com/varungor365/openapi-guard) | Detects selected structural OpenAPI contract breaks in CI. |
| Review GitHub Actions before CI runs | [actions-safecheck](https://github.com/varungor365/actions-safecheck) | Flags unsafe triggers, permissions, secrets, checkouts, runners, and mutable action references. |
| Audit an MCP server before connecting it | [mcp-audit-scanner](https://github.com/varungor365/mcp-audit-scanner) | Performs read-only AST checks on Python MCP server source. |
| Run parallel branches safely | [worktree-flow](https://github.com/varungor365/worktree-flow) | Manages isolated Git worktrees for humans and AI coding agents. |
| Evaluate RAG pipelines | [rag-eval-studio](https://github.com/varungor365/rag-eval-studio) | Compares groundedness, context relevance, and answer relevance locally. |

## Selected systems and security work

| Area | Project | Focus |
|---|---|---|
| **Application defense** | [SQLi-Blocker-WAF](https://github.com/varungor365/sqli-blocker-waf) | Defensive request inspection, rate limiting, and safe observability patterns. |
| **Privacy and secure exchange** | [Secure-Drop](https://github.com/varungor365/secure-drop) | Local-first peer exchange with WebRTC and a separately hardened signaling layer. |
| **Cryptography and local security** | [VaultDestruct](https://github.com/varungor365/vault-destruct) | Local encrypted storage with explicit destruction limitations. |
| **Systems and networking** | [ZeroCopy-Firewall](https://github.com/varungor365/zerocopy-firewall) | eBPF/XDP experimentation and performance-oriented packet filtering. |
| **AI developer tooling** | [dev-agent-toolkit](https://github.com/varungor365/dev-agent-toolkit) | Token-efficient, gitignore-aware context utilities for coding agents. |

## Why star a repository?

Star a project when it saves you time, gives you a useful starting point, or helps you learn a security or developer-tooling pattern. A focused issue, discussion, or pull request is even more valuable because it improves the next release. I do not claim production readiness where a project is experimental; each repository should state its setup requirements, threat model, and limitations in its own documentation.

## Engineering principles

| Principle | What it means in practice |
|---|---|
| **Secure defaults** | Prefer local-only binding, bounded inputs, explicit origins, timeouts, and secret-safe logs. |
| **Honest claims** | Label research and portfolio artifacts clearly instead of overstating maturity. |
| **Reproducibility** | Provide quick starts, tests, CI, dependency-update configuration, and security policies where appropriate. |
| **Responsible use** | Security-sensitive code is for defensive engineering, authorized testing, and controlled research only. |

## Current interests

Secure-by-default application design, vulnerability research in authorized environments, network and kernel observability, software supply-chain defense, privacy-preserving collaboration, and reliable AI-assisted development.

## Security reporting

If you discover a vulnerability in one of my projects, use the repository’s **Security** tab when private reporting is available. Otherwise, open a minimal issue without exploit details and request a private contact path. Please do not publish credentials, personal data, or weaponized proof-of-concept material.

- [All public repositories](https://github.com/varungor365?tab=repositories)
- [LinkedIn](https://linkedin.com/in/varungor365)
- [Email](mailto:varungor365@protonmail.com)

> **Important:** Security-sensitive repositories are provided for education, defensive engineering, authorized testing, and controlled research. Do not use them against systems, accounts, networks, or data without explicit written permission. No repository should be treated as a substitute for a professional security review.
