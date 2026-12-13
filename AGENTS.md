# Setting up holomap (for AI coding agents)

You were asked to install holomap and use it on a project. Follow these steps in order, run every check, and tell the person what you did. Do not change the target project's code: holomap only reads it. The only files you may add to the target project are `holomap.json`, `.claude/skills/holomap/SKILL.md`, a `.holomap/` line in its `.gitignore`, and (only if the person asks) a git post-commit hook.

## 1. Check the tools

```bash
python3 --version   # needs 3.10 or newer
node --version      # needs 18 or newer
git --version
```

If one is missing or too old, stop and tell the person which one; do not install system packages without asking.

## 2. Install holomap

From the holomap folder (where this file is):

```bash
npm install          # TypeScript parser, and builds viewer/vendor.js
pip install -e .     # adds the `holomap` command; inside a virtualenv if the person uses one
holomap --version    # must print "holomap 0.x.y"
```

If `pip install` is refused because the Python is externally managed, create a virtualenv first (`python3 -m venv .venv && . .venv/bin/activate`), or run holomap as `python3 -m holomap` from this folder.

Optional check that the install works: `pip install -e ".[dev]" && pytest -q` (all tests pass).

## 3. Map the target project

Ask the person for the path to their project if they have not given it. Then:

```bash
holomap analyze <project> --out <project>/.holomap --report <project>/.holomap/REPORT.md --quiet
holomap status <project> --all
```

Read `.holomap/REPORT.md` and give the person a short summary: what the system is, test coverage, the most important issues. To open the viewer: `holomap analyze <project> --serve` (http://localhost:7357).

## 4. Give their Claude Code the skill (if they use Claude Code)

```bash
holomap install-skill <project>          # skill + starter holomap.json + .gitignore entry
holomap install-skill <project> --hook   # also print the terminal view after every commit (ask first)
```

## 5. Correct the map, never the code

If the map is wrong (a public endpoint flagged as missing a sign-in check, a dynamic call holomap cannot see, a folder that should be left out), edit `<project>/holomap.json`, not the project's code. Every key is documented at the top of `holomap/config.py`. Re-run step 3 after each change.

## If something fails

- `viewer/vendor.js is missing`: run `npm install` in the holomap folder.
- No screens or components on the map: Node was not found; set `HOLOMAP_NODE=/path/to/node`.
- `not a git repository`: change impact (`--base`, `status`) needs git; plain `analyze` does not.
