---
name: polish
description: >-
  Run Michelin-Grade Quality Control & Polish against docs/specs/<NN-feature-slug>/spec.md:
  Level 1 (Types, Unit Tests & 0-Token Mechanical Architecture Linter), Level 2 (EARS
  Requirement Proof Citations), Level 3 (Autonomous Browser QA capturing
  docs/specs/<NN-feature-slug>/evidence/*.png), and Level 4 (The 4-Point UX & Code Craft
  Audit), then pause for human sign-off or ship to Git. Use after /craft completes or when
  the user invokes /polish.
---

# ✨ Skill: 4-Point UX & Code Craft Audit, Browser Proof & Ship (`/polish`)

**Purpose:** Before a feature ships, verify both **Mechanical Safety** (it compiles, passes unit/E2E tests, and passes the 0-token Mechanical Architecture Linter) and **Product Craft** (the 4-Point UX & Code Craft Audit + real browser screenshots in `evidence/*.png`).

---

## Step 1 — Level 1: Deterministic Build, Tests & 0-Token Mechanical Architecture Linter

Run the project's deterministic test and architecture suite:
- **TypeScript / Next.js:** `pnpm tsc --noEmit && pnpm test --run && pnpm build` (automatically executes `architecture.test.ts` in `< 50ms`).
- **Python / FastAPI:** `uv run ruff check . && uv run pytest` (automatically executes `test_architecture.py`).
- **PHP / WordPress:** `php -l` across all PHP files + `vendor/bin/phpunit` (automatically executes `ArchitectureTest.php`).

If any compiler error, failing test, or mechanical architecture violation occurs (e.g., file `> 300` lines, cross-feature import, `@ts-ignore`, `.skip` test tamper, or leftover `TODO:`), **fix it immediately** before proceeding.

- **Gate & Test-Tamper Immutability Check (`git diff`):** Inspect `git diff --name-only` and `git diff` against `main`. Automatically **FAIL** Level 1 if `architecture.test.*`, linter/CI configs, or pre-existing unit tests were weakened/deleted without explicit user approval, or if unapproved packages were added to `package.json` / `pyproject.toml` / `composer.json`.

---

## Step 2 — Level 2 & 3: EARS Proof Table & Autonomous First-Pass Browser QA ("Test-Before-Notify")

1. **Core Rule:** Never use the human engineer as your first-pass functional QA tester.
2. **🚫 Hard Gate — Mandatory Multi-Viewport `docs/specs/<NN-feature-slug>/evidence/*.png` & Overlap QA:**
   - Drive the live application in a real browser (via Playwright `page.screenshot()` or the `flash` `browser` subagent) across **3 responsive viewports**: **Phone (`390×844`)**, **Tablet (`768×1024`)**, and **Desktop (`1440×900`)**.
   - **0-Token DOM Bounding-Box Collision Check:** In Playwright/browser eval, verify zero horizontal overflow (`document.documentElement.scrollWidth <= window.innerWidth`) and check `getBoundingClientRect()` intersections on sticky headers, floating docks, badges, buttons, and cards so overlapping or clipped elements fail deterministically at zero LLM token cost.
   - **Map-Reduce `flash` Visual Critics (For `✨ SIGNATURE CRAFT` Features):** Test all 4 states where applicable (Happy Path, Empty State, Loading/Submission, Validation/Error State), verify zero `console.error` or network `4xx/5xx` failures, and save proof screenshots to `docs/specs/<NN-feature-slug>/evidence/` (`01-desktop.png`, `02-tablet.png`, `03-mobile.png`, etc.). When subagent tools are available, fan out lightweight `flash` visual/motion critics in parallel across the Phone/Tablet/Desktop captures (stills + interaction clip when recorded), then **merge and deduplicate** their findings in the main Frontier thread to auto-fix any layout overlap or clipping and re-capture clean proof before notifying the user.
   - Populate every row of the **`Evidence / Proof`** column in `docs/specs/<NN-feature-slug>/spec.md` (Section 4) with exact unit test citations (`feature.test.ts:L24 PASS`) and browser screenshot paths (`./evidence/01-desktop.png`, `./evidence/03-mobile.png`).

---

## Step 3 — Level 4: The 4-Point UX & Code Craft Audit

Inspect the rendered screenshots (`evidence/*.png`), live DOM, and touched source files against the **4 Craft Checkpoints** (and self-heal any gap inline before notifying the user):

- ✨ **Point 1 — Micro-Interactions & Visual Stability:**
  Buttons/toggles respond immediately on hover/active/loading; async data transitions use smooth skeletons or optimistic updates with zero jarring layout shifts (CLS).
- ✨ **Point 2 — Copy, Empty & Error Empathy:**
  Zero robotic placeholder strings (`"No data"`, `"Error 500"`). Empty states guide the user to start with a clear CTA; errors preserve user input and explain how to recover.
- ✨ **Point 3 — Keyboard & Ergonomic Flow:**
  Forms submit on `Enter`, modals/popovers close on `Escape`, focus lands naturally on open, and `Tab` order has crisp `focus-visible` rings.
- ✨ **Point 4 — Idiomatic Code Craft (Zero AI Slop):**
  Every component/module stays under the `300`-line cap, follows `docs/foundation/design-system.md` tokens (zero arbitrary hardcoded hex colors), and contains zero escape hatches or dead comments.

---

## Step 4 — Human Sign-Off Gate (`✨ SIGNATURE CRAFT` vs. `⚙️ PLUMBING`)

Output the **Craft & Polish Report**:

```markdown
## ✨ Craft & Polish Report: `<NN-feature-slug>` — [Feature Title]
**Tier:** `[✨ SIGNATURE CRAFT | ⚙️ PLUMBING]` · **Door:** `[🔄 TWO-WAY | 🚪 ONE-WAY]` · **Result:** `✅ 4/4 CRAFT AUDIT PASS`

- **Level 1 (Build, Unit Tests & Mechanical Architecture Linter):** ✅ PASS (`0` violations)
- **Level 2 (EARS Acceptance Criteria):** ✅ `[X/X]` Verified with evidence in `spec.md`
- **Level 3 (Browser Evidence `evidence/*.png`):** ✅ Saved (`./evidence/01-happy-path.png`, ...)
- **Level 4 (4-Point UX & Code Craft Audit):**
  - ✨ **Micro-Interactions & Zero CLS:** PASS
  - ✨ **Copy, Empty & Error Empathy:** PASS
  - ✨ **Keyboard & Ergonomic Flow:** PASS
  - ✨ **Idiomatic Code Craft (`<= 300` lines, zero escape hatches):** PASS
```

### Ship & Review Routing (Remote PR Default + Optional Local Review):

0. **One-Way Door Hard Safety Gate (`🚪 ONE-WAY`):**
   - Inspect `docs/specs/<NN-feature-slug>/spec.md` (`Door:`) AND `git diff --name-only` for irreversible/sensitive paths (`migrations/`, `supabase/migrations/`, auth/RBAC/RLS policies, billing/payments/credits, external webhooks/emails, or `shared/types/`).
   - If `Door: 🚪 ONE-WAY` OR any sensitive path is touched: verify `Rollback / Mitigation Plan` is populated in `spec.md` Section 2, **block silent auto-ship/merge even for `⚙️ PLUMBING`**, print a **One-Way Door Audit Box** (exact sensitive `file:line` diff summary + Rollback Plan), and require explicit human approval or human-reviewed PR before merging.

1. **DEFAULT — Remote Pull Request Flow (When `origin` Remote Exists & `--local` Not Passed):**
   - For **`⚙️ PLUMBING`** features (or once the user approves a **`✨ SIGNATURE CRAFT`** feature, or anytime the user wants to review directly inside GitHub/GitLab PR UI):
     - Mark `[x]` in `docs/planning/roadmap.md` and create the final feature commit (`feat(<NN-feature-slug>): complete and verify <summary>`).
     - Push the branch and automatically open the Pull / Merge Request with the **EARS Evidence Table** and **4-Point UX & Code Craft Audit** in the PR description:
       ```bash
       git push -u origin feat/<NN-feature-slug>
       gh pr create --title "feat(<NN-feature-slug>): <Feature Title>" --body "<Craft & Polish Report + Evidence Citations>"
       ```
       *(Supports `glab mr create` on GitLab or outputs the direct remote PR URL if CLI is unauthenticated; automatically triggers GitHub Mobile / Web PR notifications.)*
     - **Optional Instant Webhook (`NOTIFY_WEBHOOK_URL`):** If `NOTIFY_WEBHOOK_URL` (Discord / Slack / Telegram) is set in `.env` or the environment, send a non-blocking notification card with the PR URL and `4/4 Craft Audit PASS` summary.
     - Share the clickable GitHub/GitLab PR URL (plus the local URL if the user also wants to interact with it locally before clicking Merge on the PR).
2. **OPTIONAL — Local-First Interactive Review & Local Merge (`--local` or When No `origin` Remote Exists):**
   - For **`✨ SIGNATURE CRAFT`** features in local-first mode (or when no `origin` remote is configured yet):
     - Keep all verified work committed on `feat/<NN-feature-slug>`.
     - Present the live local URL (`http://localhost:...`) and `docs/specs/<NN-feature-slug>/evidence/*.png` screenshots:
       > *"✨ **READY FOR REVIEW (`<NN-feature-slug>`):** Passed all 4 UX & Code Craft checks! Review the PR on GitHub/GitLab (or test live at `<local-url>`). Reply **'open pr'** to push & create a GitHub PR, **'merge locally'** to merge `feat/<NN-feature-slug>` into local `main`, or describe any UX tweak to run a 30-second `/prototype` delta pass!"*

---

## Step 5 — Safe Feature Undo (`/polish --revert <NN-feature-slug>`)

When a shipped feature causes a post-merge regression or needs a clean rollback:

1. **Git Revert (Never `git reset --hard`):** Locate the feature's atomic commit (`git log --grep="feat(<NN-feature-slug>)" -n 1 --oneline` or PR merge commit) and run `git revert <commit-hash>`.
2. **One-Way Door Safety Pause (`🚪 ONE-WAY`):** Inspect `docs/specs/<NN-feature-slug>/spec.md`. If `Door: 🚪 ONE-WAY`, print the `Rollback / Mitigation Plan` (down-migration SQL, RLS restore, or feature-flag kill switch) and **STOP for explicit human confirmation** before executing any destructive or external rollback command.
3. **Sync Brain & Self-Healing Loop:** Flip `docs/planning/roadmap.md` (`[x]` → `[!] (reverted)`) and log the root cause in `docs/planning/issues.md` plus a regression test per `kitchen-protocol.md` §5.1.
