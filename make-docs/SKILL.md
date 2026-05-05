---
name: make-docs
description: Set up Sphinx documentation for a Python project — install deps, generate API stubs, and build HTML. Use when the user asks to create docs, generate documentation, set up Sphinx, or build an API reference. Triggers on phrases like "make docs", "generate docs", "set up sphinx", "build documentation", "create API docs".
---

1. Install deps: `uv add --dev sphinx sphinx-rtd-theme myst-parser sphinx-autodoc-typehints`
2. Create `docs/` structure:
   ```
   docs/
   ├── conf.py        (autodoc src/, theme='sphinx_rtd_theme')
   ├── index.rst
   ├── modules.rst    (sphinx-apidoc generated)
   └── usage.rst
   ```
3. Run: `sphinx-apidoc -o docs/modules/ src/`
4. Generate `docs/index.rst` with project overview, installation, and API links.
5. Build: `sphinx-build -b html docs/ _build/`
6. Report the output path: `docs/_build/index.html`
