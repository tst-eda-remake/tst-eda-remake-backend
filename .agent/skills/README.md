# Installed development skills

Source skills were reviewed before copying. Included files are Markdown references and skill instructions; no bundled executable scripts were installed. The upstream commit is pinned below for reproducibility.

| Name | Short description | Origin | License | Commit/version |
|---|---|---|---|---|
| `python-code-style` | Python style, Ruff, type-checking setup, naming, imports and docstrings. | [wshobson/agents](https://github.com/wshobson/agents/tree/e66c24f24d475dff3d34cc3042038b4003ced44e/plugins/python-development/skills/python-code-style) | MIT | `e66c24f24d475dff3d34cc3042038b4003ced44e` |
| `python-type-safety` | Type hints, generics, protocols and type narrowing. | [wshobson/agents](https://github.com/wshobson/agents/tree/e66c24f24d475dff3d34cc3042038b4003ced44e/plugins/python-development/skills/python-type-safety) | MIT | `e66c24f24d475dff3d34cc3042038b4003ced44e` |
| `python-testing-patterns` | pytest organization, fixtures, mocks, async/database testing and coverage. | [wshobson/agents](https://github.com/wshobson/agents/tree/e66c24f24d475dff3d34cc3042038b4003ced44e/plugins/python-development/skills/python-testing-patterns) | MIT | `e66c24f24d475dff3d34cc3042038b4003ced44e` |
| `python-performance-optimization` | Profiling and evidence-based CPU/memory/query optimization. | [wshobson/agents](https://github.com/wshobson/agents/tree/e66c24f24d475dff3d34cc3042038b4003ced44e/plugins/python-development/skills/python-performance-optimization) | MIT | `e66c24f24d475dff3d34cc3042038b4003ced44e` |
| `python-packaging` | Python package structure, `pyproject.toml`, builds and publishing. | [wshobson/agents](https://github.com/wshobson/agents/tree/e66c24f24d475dff3d34cc3042038b4003ced44e/plugins/python-development/skills/python-packaging) | MIT | `e66c24f24d475dff3d34cc3042038b4003ced44e` |
| `uv-package-manager` | uv environments, dependency groups, lockfiles and project workflows. | [wshobson/agents](https://github.com/wshobson/agents/tree/e66c24f24d475dff3d34cc3042038b4003ced44e/plugins/python-development/skills/uv-package-manager) | MIT | `e66c24f24d475dff3d34cc3042038b4003ced44e` |
| `async-python-patterns` | asyncio, concurrency, cancellation, timeouts and async testing. | [wshobson/agents](https://github.com/wshobson/agents/tree/e66c24f24d475dff3d34cc3042038b4003ced44e/plugins/python-development/skills/async-python-patterns) | MIT | `e66c24f24d475dff3d34cc3042038b4003ced44e` |
| `python-design-patterns` | Simplicity, separation of concerns, composition and testable design. | [wshobson/agents](https://github.com/wshobson/agents/tree/e66c24f24d475dff3d34cc3042038b4003ced44e/plugins/python-development/skills/python-design-patterns) | MIT | `e66c24f24d475dff3d34cc3042038b4003ced44e` |

Each skill folder preserves its upstream `SKILL.md`, referenced Markdown resources, and a copy of the upstream MIT `LICENSE`.

## Selection notes

- The eight Python skills come from one actively maintained, multi-agent-compatible source, so overlapping generic advice was not duplicated from other collections.
- I did not install `obra/superpowers` skills: the reviewed candidates require subagent dispatch, impose mandatory approval/design gates, or include scripts that run project tests. Those assumptions conflict with this OpenCode workflow or need a separate audit.
- I did not install Anthropic's `skill-creator` or document skills (DOCX/PDF/XLSX/PPTX). They are relevant, but bundle Python/JavaScript utilities; those scripts were not all inspected, so the safe choice was to leave them out rather than bypass the requested review. The official repository describes these document skills as Apache-2.0.
- No dedicated FastAPI/Django/Flask, pandas/SQLAlchemy, Git/PR, Docker/CI, security/OWASP, or document-authoring skill was installed. A suitable skill from a clearly licensed source was not reviewed in this pass; this library intentionally favors reviewed material over breadth.
