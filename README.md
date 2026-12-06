<div align="center">

# Code Task

**Towards More Realistic Evaluation of Feature-Level Code Generation**

[![Python](https://img.shields.io/badge/Python-3.10%2B%20(3.13%20rec.)-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Docker](https://img.shields.io/badge/Docker-24%2B-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Git](https://img.shields.io/badge/Git-Patch%20Pipeline-F05032?style=for-the-badge&logo=git&logoColor=white)](https://git-scm.com/)
[![Pytest](https://img.shields.io/badge/Pytest-F2P%20%26%20P2P-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)](https://docs.pytest.org/)
[![OpenAI](https://img.shields.io/badge/OpenAI-LLM%20API-412991?style=for-the-badge&logo=openai&logoColor=white)](https://platform.openai.com/)
[![GitHub API](https://img.shields.io/badge/GitHub-REST%20API-181717?style=for-the-badge&logo=github&logoColor=white)](https://docs.github.com/en/rest)
[![uv](https://img.shields.io/badge/uv-Package%20Manager-DE5FE9?style=for-the-badge&logo=astral&logoColor=white)](https://docs.astral.sh/uv/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)
[![arXiv](https://img.shields.io/badge/arXiv-2509.22237-b31b1b.svg?style=for-the-badge&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2509.22237)

[Problem Statement](#problem-statement) · [Our Solution](#our-solution) · [How It Works](#how-it-works) · [How to Use It](#how-to-use-it) · [Tech Stack](#tech-stack) · [Metadata](#metadata) · [Leaderboard](#leaderboard)

</div>

---

## Problem Statement

> Using a supplied working software repository, your team will build one reusable strategy for generating realistic feature-development tasks suitable for evaluating AI coding systems.
>
> Each task package should contain clear, achievable requirements, a reference implementation, and tests that verify the new feature while protecting existing functionality. Packages must identify their starting repository version and follow the supplied task interface.
>
> Reference implementations and tests must work with the repository's language, framework, dependencies, and execution environment. Validation evidence should show that implementations satisfy the requirements, feature tests detect missing or incorrect behavior, and regression checks protect existing functionality.

---

## Our Solution

**Code Task** implements an end-to-end, fully automated, three-stage pipeline (**Data Curation**, **Environment Configuration**, and **Evaluation**) that turns live open-source GitHub repositories into reproducible, hint-free feature-development benchmark tasks:

| Requirement | How Code Task Solves It |
| :--- | :--- |
| **Reusable Task-Generation Strategy** | `data_collect` mines active GitHub repositories (`release_collector.py`), identifies feature releases (`release_analyzer.py`), extracts PR diffs (`pr_analyzer.py`), and produces standardized task packages (`main.py`). |
| **Clear, Achievable Requirements** | LLM-assisted summarization converts merged PR context into pure natural-language `problem_statement` prompts (e.g., *"I want to..."*) strictly free of code hints or function signatures. |
| **Reference Implementation & Version Pinning** | Every instance records the exact `repo`, `version`, and `base_commit` alongside separated `patch` (reference implementation) and `test_patch` (test suite) diffs following a uniform JSON task interface. |
| **Language, Framework & Env Compatibility** | `docker_agent` analyzes Python versions and project dependencies (`pyproject.toml`, `setup.py`), builds cached base images (`cached_py3.x`), and provisions isolated per-instance Docker containers (`code_task_<repo>:<id>`). |
| **Feature & Regression Validation Evidence** | Automated `pytest` transition checks verify **Fail-to-Pass (F2P)** tests (fail at `base_commit`, pass after `patch`) to confirm new feature behavior, and **Pass-to-Pass (P2P)** tests to guard against regressions. |

![Code Task Pipeline](assets/paper.png)

---

## How It Works

![How Code Task Works](assets/how_it_works.png)

Code Task evaluates AI coding systems in **four deterministic steps**:

1. **Task Package Input** — Each task loads a hint-free natural-language `problem_statement`, a pinned `repo`, `version`, and `base_commit` from `dataset/codetask_v1_0.json` (or newly collected data).
2. **Isolated Container Checkout** — `docker_agent` provisions a clean Docker container (`code_task_<repo>:<id>`) with the exact Python runtime, system tools, and repository dependencies pre-installed at `base_commit`.
3. **AI Agent Execution** — The configured agent (`trae-agent`, `agentless`, or a custom `BaseAgent` subclass) explores the repository, implements the requested feature, and produces a unified Git diff (`patch_content`) while tracking token usage.
4. **Pytest Verification (F2P + P2P)** — Inside the same container, the evaluator applies the agent's patch and `test_patch`, then runs `pytest` to verify:
   - **Fail-to-Pass (F2P)**: New feature tests that failed at `base_commit` now pass.
   - **Pass-to-Pass (P2P)**: Existing regression tests continue to pass without breaking legacy behavior.
   - Results are written to `evaluation_results.json` with `success = success_f2p && success_p2p`.

---

## How to Use It

![How to Use Code Task](assets/how_to_use.png)

### 1. Install & Configure

Clone the repository, create a Python 3.13 environment, and install the package in editable mode:

```bash
git clone https://github.com/Kishan-shah12/CodeTask.git
cd CodeTask

conda create -n CodeTask python=3.13 -y
conda activate CodeTask

pip install -e .
```

Configure your API credentials in `data_collect/.secrets.toml` (only needed if mining new tasks):

```toml
[common]
github_token = "ghp_xxx"  # GitHub Personal Access Token ('repo', 'read:org')
openai_api_key = "xxx"    # OpenAI-compatible API key
```

Configure the agent(s) you want to evaluate in `docker_agent/agents.toml`:

```toml
[[agents]]
name = "trae-agent"
model = "deepseek-chat"
provider = "deepseek"
repo_url = "https://github.com/bytedance/trae-agent.git"
branch = "main"
install_command = "uv sync --all-extras"
```

### 2. Load or Mine Tasks

- **Option A — Use the ready-to-run dataset**: `dataset/codetask_v1_0.json` (156 curated instances).
- **Option B — Mine fresh GitHub releases**:
  ```bash
  code-task-collect
  python -m docker_agent.tools.main
  ```

### 3. Build or Pull Docker Images

- **Pull prebuilt images** (fastest):
  ```bash
  python scripts/pull_images.py --dataset dataset/codetask_v1_0.json --concurrency 8
  ```
- **Or build images locally**:
  ```bash
  python -m docker_agent.runner.main --agents trae-agent
  ```

### 4. Run Evaluation & Inspect Results

```bash
python -m docker_agent.runner.main --evaluate --agents trae-agent
```

Evaluation outputs are saved to `evaluation_results.json` with per-instance `success`, `success_f2p`, `success_p2p`, `passed_f2p_tests`, `passed_p2p_tests`, `total_tokens`, and `patch_application` details.

---

## Tech Stack

| Icon | Technology | Role in Code Task | Key Files / Modules |
| :---: | :--- | :--- | :--- |
| ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) | **Python 3.10+ (3.13 rec.)** | Core language for data mining, Docker orchestration, patch parsing, and evaluation | `data_collect/`, `docker_agent/`, `scripts/` |
| ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) | **Docker Engine 24+ & `docker` SDK** | Isolated, reproducible per-instance execution environments and image caching | `docker_agent/container/` |
| ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) | **Git** | Base-commit checkouts, unified diff extraction, and patch application checks | `docker_agent/parsing/patch_analyzer.py` |
| ![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) | **Pytest** | Automated F2P feature verification and P2P regression test execution & parsing | `docker_agent/parsing/pytest_parser.py` |
| ![OpenAI](https://img.shields.io/badge/OpenAI%20API-412991?style=flat-square&logo=openai&logoColor=white) | **OpenAI-Compatible LLM (`openai`)** | Summarizes PR context into hint-free natural-language task descriptions | `data_collect/pr_analyzer.py` |
| ![GitHub](https://img.shields.io/badge/GitHub%20API-181717?style=flat-square&logo=github&logoColor=white) | **GitHub REST API** | Mines repositories, release notes, pull requests, and commit histories | `data_collect/release_collector.py` |
| ![Dynaconf](https://img.shields.io/badge/Dynaconf-000000?style=flat-square&logo=toml&logoColor=white) | **Dynaconf (TOML)** | Unified configuration and secret management with `CODE_TASK_*` env overrides | `data_collect/config.py`, `*.toml` |
| ![uv](https://img.shields.io/badge/uv-DE5FE9?style=flat-square&logo=astral&logoColor=white) | **uv & Conda** | Fast Python environment provisioning and `trae-agent` installation | `docker_agent/utils/install_trae_agent.py` |
| ![tqdm](https://img.shields.io/badge/tqdm%20%26%20json__repair-FFC107?style=flat-square&logo=python&logoColor=black) | **tqdm & `json_repair`** | Pipeline progress reporting and resilient parsing of LLM JSON responses | `pyproject.toml`, `requirements.txt` |

---

## Abstract

Evaluating Large Language Models (LLMs) on repository-level feature implementation is a critical frontier in software engineering. However, establishing a benchmark that faithfully mirrors realistic development scenarios remains a significant challenge. Existing feature-level benchmarks generally suffer from two primary limitations: unrealistic task inputs enriched with code hints and significant data leakage risks due to their static nature.

To address these limitations, we propose **Code Task**, which introduces:
1. **Realistic Task Inputs** — Task inputs consist solely of natural language requirements, strictly devoid of code hints (e.g., function signatures), requiring agents to independently bridge abstract user intent and concrete code changes.
2. **Evolving Data** — A fully automated pipeline constructs new benchmark versions from the latest repositories, mitigating data contamination.

The initial release comprises **157 tasks** sourced from **27 actively maintained repositories**. Evaluating two state-of-the-art agent frameworks with four leading LLMs reveals a highest resolved rate of **29.94%**, uncovering prevalent "scope creep" and regressions where agents diverge from explicit user intent. We release Code Task, our automated pipeline, and all experimental results to facilitate further community research.

---

## Benchmark Highlights

- **Realistic Task Inputs** — Natural-language requirements (e.g., *"I want to..."*) without explicit code hints.
- **Release-Grounded Corpus** — Every instance originates from curated GitHub releases and PR histories with verified reference patches.
- **Rigorous, Evolving Pipeline** — Multi-stage automated collection applies quality filters and rolls forward continuously as new releases ship.
- **Comprehensive Regression Checks** — Fail-to-Pass (F2P) and Pass-to-Pass (P2P) `pytest` suites validate both new features and existing functionality.
- **Diverse Domains** — 27 actively maintained repositories spanning AI/ML, DevOps, web platforms, and productivity tools.

---

## Metadata

![Code Task Metadata](assets/metadata.png)

Each evaluation instance in **Code Task** contains the following attributes:

| Field | Description |
| :--- | :--- |
| `repo` | Repository name in `owner/name` format (e.g., `"home-assistant/core"`) |
| `instance_id` | Unique identifier combining repository and issue/PR number (e.g., `"home-assistant__core-153575"`) |
| `org` / `number` | GitHub organization/user and associated issue or pull request number |
| `version` | Version tag of the release containing the feature |
| `base_commit` | Git commit hash of the base version before feature implementation |
| `created_at` | ISO 8601 timestamp when the feature was released |
| `patch` | Array of source file modifications (`filename`, `status`, `additions`, `deletions`, `changes`, `patch`) |
| `test_patch` | Array of test file modifications used to validate F2P and P2P test cases |
| `problem_statement` | Human-readable natural-language description of the feature to implement |
| `test_files` | List of test file paths validating this feature |
| `processed` | Boolean flag indicating whether the instance has been validated |
| `FAIL_TO_PASS` | Tests that must pass after implementing the feature |
| `PASS_TO_PASS` | Tests that must continue passing (regression checks) |
| `docker_image` | Container image tag named like `code_task_<repo>:<id>` |

### Example Instance Structure

```json
{
  "repo": "home-assistant/core",
  "instance_id": "home-assistant__core-153575",
  "base_commit": "3f9421ab0801a339e62506c0c123066c53810efb",
  "patch": [...],
  "test_patch": [...],
  "problem_statement": "I want to ensure that when my Z-Wave adapter...",
  "created_at": "2025-10-03T16:39:14Z",
  "version": "2025.10.1",
  "org": "home-assistant",
  "number": 153575,
  "test_files": ["tests/components/zwave_js/test_config_flow.py"],
  "processed": true
}
```

---

## Prerequisites

- System Python with `uv` (used to install `trae-agent`)
- Python **3.10+** (**3.13** recommended to match configured containers)
- **Docker Engine 24+**
- Recent **Git** installation for repository cloning inside containers
- Access tokens:
  - A **GitHub personal access token** with `repo` and `read:org` permissions
  - An **OpenAI-compatible LLM API key** for PR summarization

---

## Installation

```bash
git clone https://github.com/Kishan-shah12/CodeTask.git
cd CodeTask

conda create -n CodeTask python=3.13 -y
conda activate CodeTask

pip install -e .
```

---

## Instructions

Code Task operates in three main stages: **Data Curation**, **Environment Configuration**, and **Evaluation**.

### Stage 1: Data Curation Pipeline

The data curation system mines real feature releases from GitHub across four phases:
1. **Repository Collection** (`release_collector.py`): Mines GitHub repositories based on stars and release count.
2. **Release Analysis** (`release_analyzer.py`): Analyzes release content to identify new features.
3. **PR Enhancement** (`pr_analyzer.py`): Enriches instances with PR-level diffs and LLM-generated task descriptions.
4. **Output Generation** (`main.py`): Orchestrates all phases to produce `final_analysis_results.json`.

#### 1. Configure Sensitive Information

Create `data_collect/.secrets.toml`:

```toml
# data_collect/.secrets.toml
[common]
github_token = "ghp_xxx"  # GitHub Personal Access Token with 'repo' and 'read:org' permissions
openai_api_key = "xxx"    # OpenAI-compatible API key
```

#### 2. Modify Data Collection Configuration

Adjust settings in `data_collect/config.toml` as needed.

#### 3. Run Data Collection

```bash
cd CodeTask
code-task-collect
# Or run via Python module:
# python -m data_collect.main
```

Optional CLI flags:
- `--no-cache`: Reprocess all repositories and analyses from scratch.
- `--collect-only`: Run only the repository collection phase.
- `--analyze-only`: Run only the release analysis phase.
- `--enhance-only`: Run only the PR enhancement phase.

---

### Stage 2: Environment Configuration Pipeline

Build Docker container environments to prepare evaluation infrastructure.

1. **Temporary Directory**: `docker_agent/swap/` stores `trae-agent` clones and temporary configs. First run may require several GB of disk space.
2. **Trae-Agent Configuration**: On first run, `trae-agent` is cloned into `docker_agent/swap/trae-agent/`:
   ```bash
   cd docker_agent/swap/trae-agent
   cp trae_config.yaml.example trae_config.yaml
   # Edit trae_config.yaml as needed
   ```
3. **Settings (`docker_agent/settings.toml`)**: Configure `level`, `log_file`, `max_specs_per_repo`, `docker_timeout`, and proxy settings.
4. **Build Environments**:
   ```bash
   cd CodeTask
   python -m docker_agent.runner.main --agents your_agent
   ```

---

### Stage 3: Evaluation Execution

#### 1. Dataset Transformation

```bash
cd CodeTask
python -m docker_agent.tools.main
```

> **Tip:** You can also use the preprocessed dataset file `dataset/codetask_v1_0.json` (156 curated instances used in the paper).

#### 2. Pulling Prebuilt Docker Images (Optional)

```bash
# Pull images referenced in dataset/codetask_v1_0.json (default)
python scripts/pull_images.py --dataset dataset/codetask_v1_0.json

# Pull images with 8 parallel downloads
python scripts/pull_images.py --dataset dataset/codetask_v1_0.json --concurrency 8

# Dry-run without network activity
python scripts/pull_images.py --dataset dataset/codetask_v1_0.json --dry-run
```

#### 3. Run Evaluation (Trae-Agent Default)

```bash
python -m docker_agent.runner.main --evaluate --agents your_agent
```

#### 4. Custom Agent Evaluation

1. Subclass `BaseAgent` in `docker_agent/agents/your_agent.py` (see `docker_agent/agents/trae_agent.py` for reference).
2. Register your agent in `_create_agent` inside `docker_agent/agents/manager.py`.
3. Add its entry in `docker_agent/agents.toml`:
   ```toml
   [your_agent]
   name = "Your Agent"
   model = "gpt-4"
   provider = "openai"
   install_commands = ["pip install your-agent-package"]
   repo_url = "https://github.com/your/agent"
   branch = "main"
   ```

### Output Files & Format

- `final_analysis_results*.json` — Curated evaluation summaries
- `evaluation_results.json` — Agent evaluation results
- `docker_agent/swap/` — Temporary working directory

```json
{
  "agent": "trae-agent",
  "model": "deepseek-chat",
  "instance_id": "instructlab__instructlab-3286",
  "success_f2p": false,
  "success_p2p": false,
  "success": false,
  "passed_f2p_tests": [],
  "passed_p2p_tests": [],
  "total_tokens": 542776,
  "patch_application": {
    "total_files_num": 1,
    "applied_files_num": 1,
    "applied_files": ["dspy/primitives/tool.py"],
    "patch_content": "diff --git a/dspy/primitives/tool.py ..."
  }
}
```

---

## Leaderboard

![Code Task Leaderboard](assets/board.png)

---

## License

This project is licensed under the [MIT License](LICENSE).

## Citation

If you use Code Task in your research, please cite the original paper:

```bibtex
@misc{chen2026codetaskrealisticevaluationfeaturelevel,
      title={Code Task: Towards More Realistic Evaluation of Feature-level Code Generation}, 
      author={Haorui Chen and Chengze Li and Jia Li},
      year={2026},
      eprint={2509.22237},
      archivePrefix={arXiv},
      primaryClass={cs.CL},
      url={https://arxiv.org/abs/2509.22237}, 
}
```

## Support

If you have any questions or suggestions, please email us at `hrchen@std.uestc.edu.cn` or open an issue on [GitHub](https://github.com/Kishan-shah12/CodeTask/issues).
