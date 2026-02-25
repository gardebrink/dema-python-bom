# dema-python-bom

## Project Conventions
- **Version bumping**: Always bump `version` in both `pyproject.toml` and `src/dema_python_bom/__init__.py` when changing dependencies or making any release-worthy change.
- **Lockfile**: Run `uv lock` then `uv sync` after changing dependencies in `pyproject.toml`. Always verify the sync succeeds before pushing.
- **No code**: This package contains no runtime code — only dependency declarations as extras. Do not add Python modules beyond `__init__.py`.
- **PR style**: Follow existing commit message style, e.g. "Bump X from A to B" or "Add X extra group".
- **Build system**: Uses `hatchling` as the build backend, same as `dema-common-python`.
- **Publishing**: Published to internal Nexus PyPI registry via the shared `uv-build-and-publish-pypi` GitHub workflow.
