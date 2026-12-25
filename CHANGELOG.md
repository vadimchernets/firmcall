# Changelog

## 0.1.7 — 2026-12-25

- README only: the catalogue is added from its raw address (https://raw.githubusercontent.com/vadimchernets/poly-a1-plugins/main/.claude-plugin/marketplace.json); the releases/latest/download address answers 403 in Claude Code 2.1.358. No skill changes.

## 0.1.6 — 2026-12-19

- Interface text in nine more languages (ar, bn, id, ur, sw, fil, vi, ha, am): `lang/<code>.json`, so all 20 languages of the Poly app are covered. No skill changes.

## 0.1.5 — 2026-11-10

- README only: the catalogue is added from its release file (https://github.com/vadimchernets/poly-a1-plugins/releases/latest/download/marketplace.json), so every install counts as a download of the release; the raw address stays as the fallback. A line asks for a star. No skill changes.

## 0.1.4 — 2026-10-19

- Interface text in eleven languages (de, fr, hi, ja, ko, zh added next to en, es, pt, ru, uk): `lang/<code>.json` for every language of the app.

## 0.1.3 — 2026-10-03

- Wording: no disclaimers. README and the skill start the interview from the company's own work; lint and the
  rules are unchanged.
- Tests: a tone check reddens on disclaimers, excuses and apologies in what people read (five languages).

## 0.1.2 — 2026-10-03

- README: the Zenodo DOI badge (the concept DOI always points to the latest version).

## 0.1.1 — 2026-10-03

- Zenodo DOI: the repository is archived on Zenodo; this release is the first one it records (same content as 0.1.0).

## 0.1.0 — 2026-10-02

- First release: `init`, `templates`, `build`, `export --jamf/--intune`, `lint`, `surface`, `check`, `policy`, `rls`.
- `build` writes the company's own plugin (one skill per task, with examples and tests), its private catalogue, a
  zip for the organisation's plugin library, `managed-settings.d/50-company.json`, the claude.ai console copy,
  `managed-mcp.json` when the MCP set is fixed, `company-ai-policy.json`, install scripts, the Jamf profile and
  script, the Intune script, `rls.sql` and `ROLLOUT.md` in the company's language.
- Sector templates: legal, finance, marketing agency, customer support, small business.
- Live check `tests/live_window.py`: with a real Claude Code talking to a stand-in model endpoint, the deny rule
  a cloud window carries for a red folder keeps it unread (and without the rule the same read goes through).
- The red folders' deny rules go to the claude.ai console copy only; the device file enables gatecall instead, whose
  hook holds them on every route and opens them to the red window (routecall's `profile local-red`) — a deny rule
  in the device file would shut that window too. A profile with red folders gets gatecall and `fail_closed: true`;
  `install.sh` / `install.ps1` put `managed/fallback/50-company.json` (the same rules plus the plain deny) on a
  computer with no working Python 3, where the hook cannot run.
- `init --template` starts from a neutral profile (nothing of the example agency); a profile's own open plugins
  are kept beside the template's.
