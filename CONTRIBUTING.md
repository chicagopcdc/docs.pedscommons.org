# Contributing to PCDC Documentation

Thank you for your interest in contributing to the **Pediatric Cancer Data Commons (PCDC)** / **Data for the Common Good (D4CG)** documentation site ([docs.pedscommons.org](https://docs.pedscommons.org)).

This site is built with [MkDocs](https://www.mkdocs.org/) and [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/). Documentation source files live in [`docs/`](docs/), site navigation and configuration live in [`mkdocs.yml`](mkdocs.yml), and Python dependencies are pinned in [`requirements.txt`](requirements.txt).

## Table of Contents

- [Development Environment Setup](#development-environment-setup)
- [Coding and Documentation Standards](#coding-and-documentation-standards)
- [Issue Tracking and Discussions](#issue-tracking-and-discussions)
- [Pull Request Workflow](#pull-request-workflow)
- [Useful Resources: LLMs and SMART on FHIR](#useful-resources-llms-and-smart-on-fhir)

---

## Development Environment Setup

Follow the setup instructions documented in [`README.md`](README.md) to preview and build the documentation locally.

### Prerequisites

- [Git](https://git-scm.com/)
- Python 3 (with `venv` and `pip`)

### 1. Get the Repository

If you do not have write access to the upstream repository, fork `chicagopcdc/docs.pedscommons.org` on GitHub first and clone your fork. Otherwise, clone the repository directly:

```bash
git clone https://github.com/<your-username>/docs.pedscommons.org.git
cd docs.pedscommons.org
```

### 2. Create a Virtual Environment and Install Dependencies

**macOS / Linux** (from `README.md`):

```bash
python -m venv env
source env/bin/activate
pip install -r requirements.txt
```

**Windows (Bash / WSL)** (from `README.md`):

```bash
bash
sudo apt-get update
sudo apt install python3.8-venv
python3 -m venv env
source env/bin/activate
pip3 install -r requirements.txt
```

> **Note for native Windows (PowerShell / Command Prompt):** If you are not using Bash/WSL, you can create the environment with `python -m venv env`, activate it with `env\Scripts\Activate.ps1` (PowerShell) or `env\Scripts\activate.bat` (Command Prompt), and run `pip install -r requirements.txt`.

[`requirements.txt`](requirements.txt) installs `mkdocs==1.3.0` and `mkdocs-material==8.3.3`.

### 3. Run and Preview Locally

Activate your virtual environment and start the local development server:

```bash
source env/bin/activate
mkdocs serve
```

MkDocs will serve the site locally (by default at `http://127.0.0.1:8000`) and automatically reload as you edit files.

To test generating the static site:

```bash
mkdocs build
```

You can also run `mkdocs build --strict` to catch broken links or configuration warnings before opening a pull request.

---

## Coding and Documentation Standards

This section distinguishes between conventions documented or enforced in this repository and general best practices.

### Documented Project Rules and Repository Conventions

This repository does not currently define a formal style guide, prose linter, or code formatter configuration. However, the existing repository configuration and workflows establish the following conventions:

- **Documentation files:** Markdown (`.md`) pages are stored in `docs/`. Pages included in the site navigation are listed under `nav:` in `mkdocs.yml`.
- **Static assets:** Images are placed in `docs/img/`, custom CSS in `docs/stylesheets/extra.css`, and videos in `docs/video/`.
- **MkDocs features:** `mkdocs.yml` uses the `material` theme with the `attr_list` and `pymdownx.emoji` Markdown extensions.
- **Ignored generated files:** `.gitignore` excludes `env` and `site/*`. Do not commit your virtual environment or generated `site/` output.
- **Strict build verification:** The GitHub Actions workflow (`.github/workflows/continousDeployment.yml`) runs `mkdocs build --strict` when `docs/**`, `mkdocs.yml`, or `requirements.txt` are updated on `main`. Changes should build cleanly with `--strict`.

### General Recommendations (Not Project-Specific Rules)

When writing or editing files, we recommend following these general practices:

- **Clear structure:** Use a single top-level `#` heading per page and keep heading levels sequential (`##`, `###`) without skipping levels.
- **Accessible links and media:** Use descriptive link text (avoid generic "click here" links), use relative paths for internal documentation links and images, and include descriptive alt text on images.
- **Code blocks:** Use fenced code blocks with an explicit language identifier (such as `bash` or `yaml`) when showing commands or snippets.
- **Focused changes:** Keep each pull request scoped to a single issue or topic so it is easier to review.
- **Configuration and scripts:** If you edit YAML (`mkdocs.yml`, `.github/workflows/*.yml`) or Python scripts (`.github/workflows/key.py`), preserve consistent 2-space YAML indentation and follow standard Python [PEP 8](https://peps.python.org/pep-0008/) style.

---

## Issue Tracking and Discussions

All bugs, content updates, and improvement ideas are tracked on [GitHub Issues](https://github.com/chicagopcdc/docs.pedscommons.org/issues).

### Before Opening an Issue

1. Search existing **open and closed** issues to see if someone has already reported or discussed the topic.
2. If an issue already exists, add a comment with any new context or details instead of opening a duplicate.

### How to Report a Documentation Issue or Suggest an Improvement

Open a [new issue](https://github.com/chicagopcdc/docs.pedscommons.org/issues/new) with:

- A clear, concise title summarizing the problem or suggestion.
- The affected file path (for example, `docs/DataPortalUserGuide.md`) or page URL on `docs.pedscommons.org`.
- What is incorrect, unclear, or missing (and screenshots or error output, if applicable).
- Your suggested fix or proposed update.

### Asking Questions and Discussing Changes

- For **proposed new pages, restructuring, or large edits**, open an issue first to discuss the approach with maintainers before doing extensive work.
- For **general questions** about PCDC documentation or products (as listed on the documentation home page `docs/index.md`), you can also reach out to `<pcdc_help@lists.uchicago.edu>`.

---

## Pull Request Workflow

Follow the **Dev Process** documented in [`README.md`](README.md):

1. **Create your feature branch out of `dev`:**
   Ensure your local `dev` branch is up to date, then create a new branch from `dev`:

   ```bash
   git checkout dev
   git pull
   git checkout -b docs/short-description
   ```

2. **Make the necessary changes:**
   Edit the relevant Markdown files in `docs/` (and update `mkdocs.yml` if you are adding or renaming a navigation entry).

3. **Test locally with `mkdocs serve` and/or `mkdocs build`:**
   Preview your changes in the browser with `mkdocs serve`, and verify the build succeeds cleanly:

   ```bash
   mkdocs build --strict
   ```

4. **Submit a Pull Request to the `dev` branch:**
   - Commit your changes with a clear commit message and push your feature branch to GitHub.
   - Open a Pull Request targeting the **`dev`** branch of `chicagopcdc/docs.pedscommons.org`.
   - Reference the issue in your PR description (for example, `Closes #125`), summarize what changed, and note how you tested it locally.

> **Maintainer note:** Production deployment to GitHub Pages is automated via GitHub Actions on `main` (see `.github/workflows/continousDeployment.yml`), and maintainer workflow/secrets details (including `mkdocs gh-deploy` and `act`) are documented in [`README.md`](README.md).

---

## Useful Resources: LLMs and SMART on FHIR

If you are contributing to topics involving AI tooling or healthcare interoperability—or want background on Large Language Models (LLMs) and SMART on FHIR—the following trusted resources are good starting points.

### Understanding Large Language Models (LLMs)

- **[Google Machine Learning Crash Course: Large Language Models](https://developers.google.com/machine-learning/crash-course/llm)** — Beginner-friendly introduction covering tokens, Transformers, self-attention, fine-tuning, and prompting.
- **[Hugging Face LLM Course](https://huggingface.co/learn/llm-course)** — Free, hands-on course explaining how Transformer models and tokenizers work and how to use open-source models.
- **[Anthropic Prompt Engineering Documentation](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering)** — Practical guide to structuring prompts, writing clear system instructions, and evaluating model outputs.
- **[3Blue1Brown: Neural Networks Series](https://www.3blue1brown.com/topics/neural-networks)** — Visual, intuitive explanations of neural networks, Transformers, and attention mechanisms.

### Understanding SMART on FHIR

- **[HL7 FHIR Standard Overview](https://hl7.org/fhir/overview.html)** — Official introduction to Fast Healthcare Interoperability Resources (FHIR) for standardized healthcare data exchange.
- **[HL7 SMART App Launch Implementation Guide](https://hl7.org/fhir/smart-app-launch/)** — Official HL7 specification defining how applications securely launch, authenticate (via OAuth 2.0 and OpenID Connect), request scopes, and access FHIR data.
- **[SMART Health IT Documentation](https://docs.smarthealthit.org/)** — Developer guides, client libraries, and sandbox tools for building and testing SMART on FHIR applications.
