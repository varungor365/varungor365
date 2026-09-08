# Varun Ruhella

**Cybersecurity engineer and builder of secure systems, developer tools, and applied research prototypes.**

I work across defensive security, privacy-preserving applications, low-level systems, software supply-chain risk, and AI-assisted developer tooling. My repositories are a working portfolio: some are practical utilities, while others are deliberately constrained research artifacts for controlled laboratories.

[![GitHub](https://img.shields.io/badge/GitHub-varungor365-181717?style=flat-square&logo=github)](https://github.com/varungor365)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/varungor365)
[![Email](https://img.shields.io/badge/Email-Contact-5B5B5B?style=flat-square&logo=protonmail)](mailto:varungor365@protonmail.com)

## Featured developer tools

Small, local-first utilities for safer and more predictable development workflows:

| Problem | Tool | What it does |
|---|---|---|
| A project will not start locally | [workspace-doctor](https://github.com/varungor365/workspace-doctor) | Diagnoses Python, Node.js, and Docker setup signals without installing or uploading anything. |
| Environment files are hard to share safely | [envsafe](https://github.com/varungor365/envsafe) | Inspects and redacts `.env` files without printing secret values. |
| API contracts change unexpectedly | [openapi-guard](https://github.com/varungor365/openapi-guard) | Detects selected structural OpenAPI breaking changes in CI. |
| A workflow may trust too much | [actions-safecheck](https://github.com/varungor365/actions-safecheck) | Lints GitHub Actions triggers, permissions, secrets, checkouts, runners, and action refs. |
| An MCP server needs a preflight review | [mcp-audit-scanner](https://github.com/varungor365/mcp-audit-scanner) | Performs read-only AST checks on Python MCP server source. |
| Parallel branches need isolated worktrees | [worktree-flow](https://github.com/varungor365/worktree-flow) | Provides safe Git worktree workflows for humans and AI coding agents. |

## What I build

| Area | Selected work | Engineering focus |
|---|---|---|
| **Application defense** | [SQLi-Blocker-WAF](https://github.com/varungor365/sqli-blocker-waf) | Request inspection, reverse-proxy behavior, rate limiting, and safe observability. |
| **Privacy and secure exchange** | [Secure-Drop](https://github.com/varungor365/secure-drop) | WebRTC-based peer exchange with a separately hardened signaling layer. |
| **Cryptography and local security** | [VaultDestruct](https://github.com/varungor365/vault-destruct) | Local encrypted storage, password-derived keys, and explicit destruction limitations. |
| **Supply-chain security** | [SupplyGuard](https://github.com/varungor365/supplyguard) | Dependency risk analysis, package intelligence, and defensive review workflows. |
| **Systems and networking** | [ZeroCopy-Firewall](https://github.com/varungor365/zerocopy-firewall) | eBPF/XDP experimentation, packet filtering, and performance-oriented systems work. |
| **AI developer tooling** | [Voice-to-App](https://github.com/varungor365/voice-to-app) | Audio transcription, structured generation, and traversal-safe local output. |
| **Developer workflow security** | [Actions-Safecheck](https://github.com/varungor365/actions-safecheck) | Read-only GitHub Actions checks for unsafe triggers, permissions, secrets, checkouts, runners, and mutable actions. |

## Technical interests

My current interests include secure-by-default application design, vulnerability research in authorized environments, network and kernel observability, software supply-chain defense, privacy-preserving collaboration, and reliable AI-assisted development. I value small, reviewable changes, explicit threat models, reproducible tests, and documentation that states limitations as clearly as capabilities.

## Engineering principles

| Principle | How it appears in my work |
|---|---|
| **Secure defaults** | Local-only binding, bounded inputs, explicit origins, timeouts, and secret-safe logs wherever the design permits. |
| **Honest claims** | Experimental projects are labeled as research or portfolio artifacts instead of being presented as production-ready without evidence. |
| **Reproducibility** | Repositories include setup guidance, dependency-update configuration, security policies, and lightweight automated checks where appropriate. |
| **Responsible use** | Security-sensitive code is intended only for systems and environments where the operator has explicit authorization. |

## Repository guide

The public repository set spans security research, privacy tools, AI utilities, web applications, and developer workflow tools. Start with the featured projects above, then browse the repository topics and README files for the implementation details, current status, and limitations of each project.

> **Important:** Security-sensitive repositories are provided for education, defensive engineering, authorized testing, and controlled research. Do not use them against systems, accounts, networks, or data without explicit written permission. No repository should be treated as a substitute for a professional security review.

## New practical tools

I am also building focused utilities for common developer workflows:

| Need | Repository |
|---|---|
| Diagnose a broken local project setup | [workspace-doctor](https://github.com/varungor365/workspace-doctor) |
| Inspect and redact `.env` files safely | [envsafe](https://github.com/varungor365/envsafe) |
| Catch breaking OpenAPI changes in CI | [openapi-guard](https://github.com/varungor365/openapi-guard) |
| Draft honest release notes from git history | [release-craft](https://github.com/varungor365/release-craft) |
| Review GitHub Actions workflows before CI | [actions-safecheck](https://github.com/varungor365/actions-safecheck) |
| Manage parallel Git worktrees for branches and AI agents | [worktree-flow](https://github.com/varungor365/worktree-flow) |

Each project is intentionally small, local-first where practical, and designed to produce a useful result within minutes of cloning. If one solves a real problem for you, a star helps other developers find it.

## Start here

If you are browsing for a practical project, begin with the repository that matches your goal:

| You want to… | Start with |
|---|---|
| Inspect a defensive web-security pattern | [SQLi-Blocker-WAF](https://github.com/varungor365/sqli-blocker-waf) |
| Send files peer-to-peer without a cloud upload | [Secure-Drop](https://github.com/varungor365/secure-drop) |
| Explore local encrypted storage | [VaultDestruct](https://github.com/varungor365/vault-destruct) |
| Audit MCP server configurations | [MCP Audit Scanner](https://github.com/varungor365/mcp-audit-scanner) |
| Build RAG or LLM tooling | [RAG Eval Studio](https://github.com/varungor365/rag-eval-studio) or [Tiny RAG](https://github.com/varungor365/tiny-rag) |
| Self-host AI and automation services | [Self-Host Starter](https://github.com/varungor365/self-host-starter) |

## Collaboration and support

I am interested in collaborating on defensive security engineering, secure developer tooling, privacy-preserving applications, systems research, and responsible vulnerability disclosure.

If a repository helps you learn, prototype, or solve a real problem, please **star that specific repository**. Stars help other developers discover the project; a focused issue, discussion, or pull request is even more useful feedback.

* [LinkedIn](https://linkedin.com/in/varungor365)
* [Email](mailto:varungor365@protonmail.com)
* [All repositories](https://github.com/varungor365?tab=repositories)

## Security reporting

If you discover a vulnerability in one of my projects, please use the repository’s **Security** tab when private reporting is available. Otherwise, open a minimal issue without exploit details and request a private contact path. Please do not publish credentials, personal data, or weaponized proof-of-concept material.
