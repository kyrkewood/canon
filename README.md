# Canon

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/canon-logo-dark.png" />
    <img src="docs/canon-logo.png" alt="Canon" width="160" />
  </picture>
</p>

**Canonical baseline for building with AI agents – rules, standards, and CI with enough firepower to enforce them.**

**Agents:** works with Cursor, Claude Code, Codex, Lovable, or anything that can edit a project and follow Markdown — not tied to one AI vendor.  
`AGENTS.md` is the **source of truth**. Discovery differs by tool:

| Tool | How it finds Canon rules |
|------|--------------------------|
| **Codex** (and similar) | Often auto-reads `AGENTS.md` |
| **Cursor** | Project rule [`.cursor/rules/agents.mdc`](.cursor/rules/agents.mdc) points at `AGENTS.md` (applied by `apply.sh`) |
| **Claude Code** | [`CLAUDE.md`](CLAUDE.md) points at `AGENTS.md` (applied by `apply.sh`) |
| **Other** | Paste “Follow AGENTS.md” as a standing instruction if the tool has no auto-discovery |

**Hosting / CI:** GitHub is the **default** (Actions + `gh` + PR-to-`main`). Other forges are fine if you keep the same shape: remote → branch → merge request → merge-blocking checks.

You get:

1. **Agent instructions** so the AI behaves like a careful engineer  
2. **Engineering standards** (security, accessibility, AI integration, architecture)  
3. **CI gates from day one** (GitHub Actions templates; adapt elsewhere if needed)  

**New to all this?** Start here → [`ADOPT.md`](ADOPT.md) (includes a copy-paste “fetch and apply” prompt).

**Comfortable in a terminal?** Use the 60-second start below.

License: [MIT](LICENSE).

---

## Who this is for

- Starting a **new** product and want a sane baseline  
- Adding structure to an **existing** project  
- Using **AI coding agents** and wanting them guided, not freestyling  
- People who **don’t know Git** but can paste a prompt into an AI tool  

---

## Fastest start (prompt-only)

1. Open your project in Cursor / Claude Code / Codex / Lovable (or similar).  
2. Paste the prompt from [`ADOPT.md`](ADOPT.md) (section **Fetch & apply**).  
3. Answer its short setup questions (or say “use defaults”).  
4. When it finishes, say: *Walk me through CANON_NEXT_STEPS.md in plain language.*

That’s it for the install. The next-steps file lists the few human clicks (usually GitHub settings).

---

## 60-second start (terminal)

### 1. Get Canon

```bash
git clone https://github.com/kyrkewood/canon.git
cd canon
```

### 2. Apply it to your project

```bash
./scaffold/apply.sh ~/projects/my-app
```

Existing project:

```bash
./scaffold/apply.sh /path/to/your-repo
```

With a UI (accessibility CI on):

```bash
./scaffold/apply.sh /path/to/your-repo --with-ui
```

Already have some of these files? Apply prints diffs when they differ (no overwrite). Use `--force` to overwrite after confirm; agents/CI add `--yes`.

### 3. Finish the tiny checklist

Open `CANON_NEXT_STEPS.md` in the target project. Delete it when you’re done.

---

## What you get

| Piece | Purpose |
|-------|---------|
| `AGENTS.md` | Short master doc: always-on agent rules plus a “load when” table |
| `docs/agent/` | On-demand detail: git delivery, PR writing, end-of-task checklist |
| `PROJECT_RULES.md` | Engineering non‑negotiables (principles, code, tests, CI) |
| `SECURITY.md` | Secrets, encryption, OWASP-oriented checks, privacy/logging |
| `ACCESSIBILITY.md` | WCAG targets and UI rules |
| `AI_INTEGRATION.md` | APIs / MCP / agent-friendly design |
| `ARCHITECTURE.md` | Short living map of *this* product (you fill it in) |
| `HOUSE_STYLE.md` | Prose, dates, spelling (identifiers stay ecosystem English) |
| `docs/features/` | Living feature docs (purpose, behavior, edge cases, decisions) |
| `docs/session-handoff.md` | Agents suggest a fresh session at natural breaks, with a paste-ready resume prompt |
| `scaffold/infra/aws-free/` | Optional AWS free-tier CDK starter ([feature doc](docs/features/infrastructure.md)); copy with `apply.sh --infra=aws-free` |
| `.github/workflows/*` | Secrets scan, dependency review, SAST, quality (+ a11y if UI) |

**Rules without CI are wishes.** Canon installs merge-blocking workflows when your host supports them.

---

## Using it day to day

1. Open the project in your coding agent.  
2. Standing instruction: *Follow AGENTS.md.* It points to the other docs and says when to load them. Cursor/Claude Code get pointers from apply; Codex often auto-reads `AGENTS.md`.  
3. When work touches security, UI, or APIs, also load the matching domain doc.  
4. Keep PR copy a **skim** (1–3 bullets: what changed and why). UI changes include before/after screenshots. See `AGENTS.md`.

You mostly **don’t edit Canon itself** for each product. You apply it, fill product-specific blanks, and ship.

---

## After apply — the only steps you can’t skip

Printed again in `CANON_NEXT_STEPS.md`:

1. **GitHub remote** — `gh repo create … --source=. --remote=origin` (or `apply.sh --github`)  
2. **Baseline PR to `main`** — branch → push → `gh pr create` (or `--open-pr`); do not stop at local commits; do not auto-merge  
3. **Match CI to your toolchain** — e.g. `npm run lint` / `typecheck` / `test`, or edit `quality.yml`  
4. **Fill product blanks** in `SECURITY.md`, `ARCHITECTURE.md`, and `HOUSE_STYLE.md` (others if relevant)  
5. **Protect `main`** — Dependency graph + required status checks  
6. **Delete** `CANON_NEXT_STEPS.md` after the baseline PR is merged  

Longer optional checklist: `CANON_CHECKLIST.md` (from `scaffold/PROJECT_CREATION.md`).

### Credit (optional)

If you’re willing, link back from your project README — it helps others find Canon:

```markdown
Baseline from [Canon](https://github.com/kyrkewood/canon).
```

Or apply with `--credit` to append that line. Not required; skip for private/internal repos.

---

## Apply script options

```bash
./scaffold/apply.sh --help
```

| Flag | Meaning |
|------|---------|
| `--stack=node\|python\|none` | Prefill `quality.yml` (default: auto-detect) |
| `--with-ui` | Accessibility workflow active (you still wire axe) |
| `--infra=aws-free\|none` | Opt in to the AWS free-tier CDK starter: `infra/`, Infra synth and Infra deploy workflows, an infra job in `quality.yml` (default: `none`) |
| `--house-style=uk\|general` | Starter copied to `HOUSE_STYLE.md` (default: uk) |
| `--force` | Overwrite differing files (diffs + TTY confirm) |
| `--yes` | With `--force`, skip confirm (agents/CI) |
| `--infra=aws-free\|none` | Copy the AWS free-tier CDK starter to `infra/` (default: `none`) |
| `--credit` | Append the Canon credit line to `README.md` |
| `--github[=owner/name]` | Ensure git repo + GitHub `origin` (`gh repo create` if needed) |
| `--public` | With `--github`, create a public repo (default private) |
| `--open-pr` | Branch, commit, push, and open the baseline PR to `main` |

---

## What’s in this repo (map)

```
ADOPT.md                  ← start here if you only use AI chat
README.md                 This file
LICENSE                   MIT
docs/canon-logo.png       Logo (source mark)
docs/canon-logo-dark.png  Logo, inverted on a transparent background (dark mode)
docs/canon-logo.svg       Same mark (SVG wrapper)
docs/canon-social.png     Social preview 1280×640
docs/canon-social.svg     Social preview SVG
AGENTS.md                 Master doc (source of truth, kept small)
docs/agent/               On-demand agent detail (git, PRs, checklist)
CLAUDE.md                 Claude Code pointer → AGENTS.md
.cursor/rules/agents.mdc  Cursor pointer → AGENTS.md
PROJECT_RULES.md          Engineering norms
SECURITY.md               Security & privacy
ACCESSIBILITY.md          Accessibility
AI_INTEGRATION.md         AI / API / MCP
ARCHITECTURE.md           Product architecture template
HOUSE_STYLE.md            This product’s living prose rules (not the apply source)
docs/features/            Feature docs kit (template + guide)
                          infrastructure.md covers the AWS starter
docs/session-handoff.md   Fresh-session nudge + resume prompt (loaded on demand)
docs/house-style/         Starters (`uk.md`, `general.md`) copied into HOUSE_STYLE.md on apply
evals/                    Light value checks (scenarios + scorecard + apply smoke)
scripts/verify.sh         Local verify umbrella (also CI)
.cursor/rules/            Optional Cursor reinforcement of AGENTS delivery
scaffold/
  apply.sh                Terminal apply
  PROJECT_CREATION.md     Full creation checklist
  ci/                     Workflow templates
  infra/aws-free/         Optional AWS free-tier CDK starter (TypeScript)
```

---

## Plan

**Done**
- Agent rules + domain rulebooks + apply/CI scaffold
- Compressed git authority (Route A/B; merge only on “merge …”)
- Minimal-change, thin-slice / stuck handling, feature docs, field conventions
- Light evals: apply smoke + real scratch scenarios (not meta diary)
- AWS free-tier CDK starter in `scaffold/infra/aws-free/` (offline checks in `verify.sh`)
- House style: starters in `docs/house-style/`; apply copies one into `HOUSE_STYLE.md`; identifiers stay ecosystem English

**Next**
- Re-run scenarios after AGENTS / apply changes; keep RESULTS honest
- Optional: ship-capability harness with a disposable remote

**Later**
- Optional example layouts under `scaffold/examples/` (still not default apply)
- Docs-site / MCP scaffolds only if many products need the same shape

---

## Improving Canon

This repo is the **source** of the baseline. Change standards here, then re-apply to products: diffs show up when files differ; `--force` confirms overwrite on a TTY; `--force --yes` for non-interactive.

Before opening or merging a Canon PR:

```bash
./scripts/verify.sh
```

This also typechecks, tests, and synthesizes the infra starter offline (skipped if `npm` is missing).

Evals: [`evals/`](evals/). This repo is **Route A**; `.cursor/rules/canon-delivery.mdc` matches that. Products pick A or B at apply (§7b).

---

## License

[MIT](LICENSE) — free to use, copy, modify, and ship in your own products. Keep the copyright notice.
