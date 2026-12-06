<div align="center">

# Accessibility Statement

**Making Code Task clear, usable, and inclusive for every developer and researcher.**

[![Accessibility](https://img.shields.io/badge/Accessibility-Committed-059669?style=for-the-badge&logo=accessibility&logoColor=white)](#our-commitment)
[![Docs](https://img.shields.io/badge/Docs-Plain%20Language-2563EB?style=for-the-badge&logo=readthedocs&logoColor=white)](#accessibility-practices)
[![CLI](https://img.shields.io/badge/CLI-Keyboard%20Only-0F172A?style=for-the-badge&logo=gnubash&logoColor=white)](#accessibility-practices)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

[Our Commitment](#our-commitment) · [Accessibility Practices](#accessibility-practices) · [Reporting Barriers](#reporting-an-accessibility-barrier) · [Contributor Checklist](#contributor-accessibility-checklist)

</div>

---

## Our Commitment

**Code Task** is committed to ensuring that our documentation, diagrams, CLI tools, and benchmark outputs are easy to read, navigate, and use—including for people who rely on screen readers, keyboard-only navigation, high-contrast themes, or assistive technologies.

We continuously work to remove barriers across our repository so anyone can evaluate AI coding systems without unnecessary friction.

---

## Accessibility Practices

| Area | How Code Task Supports Accessibility |
| :--- | :--- |
| **Documentation Structure** | Clear heading hierarchy (`H1` → `H2` → `H3`), concise plain-language explanations, and structured Markdown tables in [README.md](README.md) and [SECURITY.md](SECURITY.md). |
| **Visual Diagrams & Color** | High-contrast diagrams (`assets/*.png`) with large sans-serif fonts, explicit step numbering (`1`–`4`), directional labels, and descriptive `alt` text so information is never conveyed by color alone. |
| **Keyboard-Only & CLI Workflows** | All pipelines (`code-task-collect`, `docker_agent.runner.main`, `scripts/pull_images.py`) run 100% from the terminal with standard flags (`--help`, `--dry-run`, `--verbose`) and zero mouse-only interfaces. |
| **Screen-Reader Friendly Outputs** | Structured JSON schemas (`dataset/codetask_v1_0.json`, `evaluation_results.json`) and TOML configuration files (`settings.toml`, `agents.toml`) parse cleanly with standard text and assistive tools. |
| **Color-Blind Safe Distinction** | Statuses use explicit text labels (`BEFORE: FAIL`, `AFTER: PASS`, `Resolved%`, `Applied%`) alongside color coding. |

---

## Reporting an Accessibility Barrier

If you encounter any part of **Code Task**—documentation, diagrams, CLI output, or configuration—that is difficult to read, navigate, or use with assistive technology, please let us know:

1. **GitHub Issue (Preferred):**  
   Open an issue at [github.com/Kishan-shah12/CodeTask/issues/new](https://github.com/Kishan-shah12/CodeTask/issues/new) with the label `accessibility`.
2. **Email:**  
   Write to **[kishansah574@gmail.com](mailto:kishansah574@gmail.com)** with the subject `[ACCESSIBILITY] Code Task - <brief summary>`.

### What to Include
- **Location:** File path, diagram, or CLI command where you encountered the barrier.
- **Assistive Tool / Environment (Optional):** Screen reader, OS, terminal, or browser used.
- **Suggestion:** How we can make it clearer or easier to use.

| Stage | Target Response |
| :--- | :--- |
| **Acknowledgement** | Within **48 hours** |
| **Review & Plan** | Within **5 business days** |

---

## Contributor Accessibility Checklist

When adding new features, diagrams, or documentation to **Code Task**, please follow this quick checklist:

- [ ] Use clear, descriptive link text (avoid generic *"click here"*).
- [ ] Add meaningful `alt` text for every image or diagram in Markdown.
- [ ] Never rely on color alone—pair colors with text labels, icons, or numbers.
- [ ] Keep CLI flags documented with `--help` descriptions and plain-text logs.
- [ ] Maintain clean heading order without skipping heading levels.

---

Thank you for helping make **Code Task** accessible to everyone!
