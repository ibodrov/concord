# AGENTS

Start here:

- [it/README.md](it/README.md)
- [README.md](README.md)
- [NOTES.md](NOTES.md)

Working approach:

- Read the nearest module `README.md` before editing code in that area.
- Keep `console2/`, backend modules, and runtime/agent changes separated unless the task is explicitly cross-cutting.
- When investigating `it/console` UI test failures, inspect screenshots from `it/console/target/screenshots/` and prefer native vision/image tools when available; use OCR or terminal renderers only as fallback.

Fork workflow:

- Keep fork commits on top of the latest upstream `master` tip.
- Integrate upstream PRs with squash-and-merge style commits: use a short commit subject and no commit body.
- Maintain the fork changelog under `## Fork Changelog` in the description of [PR #2](https://github.com/ibodrov/concord/pull/2).
- Match the existing entry style and link to the relevant PR or commit.
- Leave `CHANGELOG.md` unchanged for fork changes. Do not open a separate changelog PR.
