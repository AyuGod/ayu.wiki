# Contributing, Testing & CI

## License & Contribution Policy

- **License**: Proprietary — see [`LICENSE.md`](https://github.com/AyuGod/ayu/blob/master/LICENSE.md) (Pull Requests Only; no redistribution without permission).
- **Guidelines**: See [`CONTRIBUTING.md`](https://github.com/AyuGod/ayu/blob/master/CONTRIBUTING.md) and [`SECURITY.md`](https://github.com/AyuGod/ayu/blob/master/SECURITY.md).
  - Keep `src/dashboard.ts/` TypeScript compiled output (`src/dashboard.ts/compiled/`) up to date via `npm run build:dash`.

---

## Local Verification Commands

Run these checks from the repository root before opening a PR:

```powershell
# 1. Verify uv.lock matches pyproject.toml
uv lock --check

# 2. Verify all 38 builtin tools discover cleanly without circular imports
uv run python scripts/check_tool_discovery.py

# 3. Audit Win32-only imports/calls for cross-platform safety guards
uv run python scripts/audit_win32_safety.py

# 4. Run pytest suite
uv run pytest

# 5. Lint & typecheck
uv run ruff check src scripts
uv run pyright
uv run pyrefly check
```

---

## GitHub Actions Workflows (`.github/workflows/`)

| Workflow | Trigger / Purpose |
|---|---|
| `ci.yml` | Automated lint, tool-discovery, Win32 safety audit, and test checks |
| `repo-guards.yml` | Repository hygiene, lockfile consistency, and structure guards |
| `codeql.yml` | GitHub CodeQL static security analysis |
| `osv-scanner.yml` | OSV-Scanner dependency vulnerability scanning |
| `changelog.yml` | Automated `CHANGELOG.md` updates (`scripts/generate_changelog.py`) |
