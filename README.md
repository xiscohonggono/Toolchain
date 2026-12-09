# Toolchain

Pinned CLI versions for my WSL machine, managed by [mise](https://mise.jdx.dev) and kept current by Renovate.

- `mise.toml` — the CLIs and their versions.
- `mise.lock` — checksums and download URLs (linux-x64) so `mise install` verifies every artifact; `.mise/locks/` holds the npm dependency graphs it references. Refresh with `mise lock --platform linux-x64` after changing a version.
- `.github/workflows/verify.yml` — every PR and push to `main` runs `mise install`, `mise doctor`, and a version check of every tool (including `osv-scanner`), so a bad pin fails before merge.
- `renovate.json` — update rules: new versions wait 3 days (majors, and `npm:` / `pipx:` tools, 7 days; majors also need dashboard approval); security fixes skip the wait; nothing auto-merges.

Apply after merging a PR:

```bash
git pull && mise install
```

Not tracked here: `git`, `make` (apt), `docker`, `pnpm` (Windows side), and `claude` (self-updates).
