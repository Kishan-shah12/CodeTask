<div align="center">

# Security Policy

**Keeping Code Task, its contributors, and evaluation environments safe.**

[![Security Policy](https://img.shields.io/badge/Security-Policy-059669?style=for-the-badge&logo=shield&logoColor=white)](#reporting-a-vulnerability)
[![Responsible Disclosure](https://img.shields.io/badge/Disclosure-Coordinated-2563EB?style=for-the-badge&logo=lock&logoColor=white)](#response-timeline)
[![Container Isolation](https://img.shields.io/badge/Execution-Docker%20Isolated-2496ED?style=for-the-badge&logo=docker&logoColor=white)](#security-best-practices)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

[Supported Versions](#supported-versions) · [Reporting a Vulnerability](#reporting-a-vulnerability) · [Response Timeline](#response-timeline) · [Security Best Practices](#security-best-practices) · [Scope](#scope)

</div>

---

## Supported Versions

Security updates and patches are actively maintained for the following versions of **Code Task**:

| Version | Branch / Tag | Status |
| :--- | :--- | :--- |
| **1.0.x (Latest)** | `main` | :white_check_mark: Supported |
| **< 1.0.0** | Legacy / Pre-release | :x: Unsupported |

---

## Reporting a Vulnerability

> [!IMPORTANT]
> **Please do NOT report security vulnerabilities through public GitHub issues, pull requests, or discussions.** Publicly disclosing an unpatched issue puts all users at risk.

If you discover a security vulnerability in **Code Task**, please report it privately through one of the following channels:

1. **GitHub Security Advisories (Preferred):**  
   Open a private advisory at [github.com/Kishan-shah12/CodeTask/security/advisories/new](https://github.com/Kishan-shah12/CodeTask/security/advisories/new).
2. **Email:**  
   Send details directly to **[kishansah574@gmail.com](mailto:kishansah574@gmail.com)** with the subject line `[SECURITY] Code Task - <brief summary>`.

### What to Include in Your Report

Providing clear details helps us reproduce and resolve the issue quickly:

- **Summary & Impact:** A brief description of the vulnerability and what an attacker could achieve.
- **Affected Component:** File path, module (`data_collect/`, `docker_agent/`, `scripts/`), or configuration affected.
- **Steps to Reproduce:** Minimal commands, payload, or proof-of-concept to reproduce the issue.
- **Suggested Fix (Optional):** Any recommended patch or mitigation if you have one.

---

## Response Timeline

We follow a transparent, coordinated disclosure process:

| Stage | Target SLA | What Happens |
| :--- | :--- | :--- |
| **1. Acknowledgement** | Within **48 hours** | We confirm receipt of your report and assign a maintainer. |
| **2. Triage & Assessment** | Within **5 business days** | We reproduce the issue, assess severity, and determine the fix plan. |
| **3. Fix & Verification** | Severity-dependent | Critical/High issues are prioritized for immediate patching and testing. |
| **4. Coordinated Disclosure** | Upon patch release | A fix is published and credit is given to the reporter (if desired). |

---

## Security Best Practices

Because **Code Task** mines external repositories, calls LLM APIs, and executes AI-generated code inside Docker containers, we strongly recommend following these practices:

### 1. Protect API Keys & Tokens
- Store credentials in `data_collect/.secrets.toml` or `.env` — **never commit them** to Git.
- Prefer environment variable overrides with the `CODE_TASK_` prefix (via Dynaconf) in CI/CD or shared machines.
- Scope your GitHub Personal Access Token strictly to the minimum required permissions (`repo`, `read:org`) and rotate keys periodically.

### 2. Isolate Docker Execution
- `docker_agent` runs untrusted repository code and AI-generated patches inside isolated containers (`code_task_<repo>:<id>`).
- **Never** mount sensitive host directories (e.g., `~/.ssh`, `~/.aws`, or host root) into evaluation containers.
- Run Docker in rootless mode or with least-privilege daemon settings whenever possible.

### 3. Verify External Agents & Images
- Review any custom `install_command` or `repo_url` entries before adding them to `docker_agent/agents.toml`.
- When using `scripts/pull_images.py`, verify the registry source (`DEFAULT_REMOTE_PREFIX`) and run `--dry-run` first if unsure.

---

## Scope

| In Scope | Out of Scope |
| :--- | :--- |
| Command injection, path traversal, or container-escape bugs in `docker_agent/` or `scripts/` | Vulnerabilities inside third-party repositories mined as benchmark targets |
| Accidental secret/token exposure in logs or configuration loaders (`data_collect/config.py`) | Rate-limiting or issues on external LLM / GitHub APIs themselves |
| Unsafe patch parsing or arbitrary host file overwrites in `docker_agent/parsing/` or `execution/` | Theoretical issues without a realistic attack vector or reproduction |

---

Thank you for helping keep **Code Task** secure!
