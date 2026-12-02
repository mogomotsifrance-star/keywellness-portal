# Key Wellness — Financial Portal
## CLAUDE.md — Read this at the start of every session

---

## What This Project Is

Key Wellness is a financial wellness portal for clients in Botswana. It helps users understand and improve their financial health through assessments, tools, coaching bookings, and progress tracking. The platform is built for a Botswana audience — currency is BWP (Pula), and the tone is warm, professional, and empowering.

**Live site:** https://portal.keywellness.co.bw (GitHub Pages custom domain. The old
`mogomotsifrance-star.github.io/keywellness-portal` address 301-redirects here, so
checking a deploy against it shows only a redirect page and looks like a failed deploy)
**Test site:** https://keywellness-portal.mogomotsifrance.workers.dev (a Cloudflare **Worker**, not Pages — see Deployment. Replaced Netlify, which ran out of credits)
**Contact email:** wellness@keywellness.co.bw

---

## Branch Rules — CRITICAL

- **NEVER commit or push to `main` directly**
- Always work on the `dev` branch
- `dev` → builds and deploys the Cloudflare Worker test site (**check that the build passed** — see Deployment)
- `main` → deploys automatically to GitHub Pages (live site)
- Only merge `dev` into `main` when changes are tested and approved

```bash
# Always confirm you are on dev before making changes
git checkout dev
git status
```

### Check your base branch before you start

A branch cut from `main` looks like a clean feature branch and is not — merging
it into `dev` drags a `main` → `dev` backflow along with your change. Cloud
sessions are cut from `main` by default, and a fresh clone may not list
`origin/dev` as a ref at all until you fetch: `git branch -a` showing only
`main` does **not** mean `dev` is missing.

So, first thing in every session:

```bash
git fetch origin                            # a fresh clone may not have dev yet
git checkout -B <your-branch> origin/dev
```

Already committed on a branch cut from the wrong base? Rebase it onto `dev`
rather than merging:

```bash
git rebase --onto origin/dev $(git merge-base origin/dev HEAD) <your-branch>
```

Before merging anything into `dev`, confirm the branch carries only your work:

```bash
git fetch origin
git diff --stat $(git merge-base origin/dev origin/main) origin/main  # expect empty
git diff --stat origin/dev...<your-branch>                            # expect your files only
```

A non-empty first diff means `main` holds content `dev` lacks, and your merge
would carry it into `dev` under the label of your change. Stop and ask before
pushing.

**Note the three dots** in the second command. `git diff origin/dev <branch>`
with two dots compares the two tips and lists everything on `dev` that your
branch lacks — on this repo that is 20 files of unrelated migrations, and it
tells you nothing about your merge. Three dots diffs against the merge base,
which is what the merge will actually apply.

---

## Deployment — how the two sites actually update

Both of these have been described wrongly in this file before, and it cost a
week of work being "tested" against a stale site. The facts:

### Test site — a Cloudflare **Worker**, not Pages, and not Netlify

The URL is `*.workers.dev`, not `*.pages.dev`. In the dashboard it lives under
**Compute (Workers) → `keywellness-portal`**, not under Pages. Netlify is gone.

A Workers Build is connected to this GitHub repo and fires on every push to
**`dev`**. Its settings: build command **None**, deploy command
**`npx wrangler deploy`**, root directory **`/`**. CI runs `npm clean-install`
first, so `node_modules` exists on disk by the time wrangler runs.

**`.assetsignore` at the repo root is load-bearing.** `wrangler.jsonc` sets
`assets.directory` to `"."`, so wrangler uploads *the entire repository* as
static assets unless a path is listed there. Two consequences:

1. **A large file in the repo breaks the deploy.** Cloudflare's limit is 25 MiB
   per asset. `npm clean-install` pulls `@deno/linux-x64-glibc/deno` — about
   92 MB — into `node_modules`, and every build from 26 Aug to 2 Sep 2026 failed
   on it, silently, for a week. Adding a dependency with a big binary will do
   this again; `node_modules/` is ignored now, but check the deploy after any
   change that adds one.
2. **Anything not ignored is served publicly.** The SQL schema, the build notes
   and the test suites were all fetchable at
   `keywellness-portal.mogomotsifrance.workers.dev/<path>` until `.assetsignore`
   landed. Add server-side or internal files to it, not just build artefacts.

**A failed build is silent.** Nothing notifies anyone — no Action, no email, no
check on the commit. The site simply keeps serving the last deployment that
worked, which looks identical to a site that deployed fine. So after pushing to
`dev`, open **Deployments → Build history** and confirm the top row is green
before you test anything, and before you believe a test result.

### Edge Functions — deploy from the repo, then prove it

Edge Functions are not branched: a deploy is live for both sites at once.
On 13 Oct 2026 a hand-assembled deploy payload shipped placeholder text
(`advance-recommendation` v6, broken for 3.5 minutes), and a scripted edit put
backspace bytes into the repo copy. See BUILD-NOTES "Incident". The rule:

1. Deploy with the CLI from committed files:
   `supabase functions deploy <name> --project-ref tarmpqxsabbehgjaonfz`
   (Tshenolo or Lone logs in with their own token). The MCP deploy tool is a
   fallback only. On Tshenolo's Windows machine add `--use-api` (no Docker);
   the CLI there uploads CRLF line endings, which is harmless and which the
   verifier reports rather than hides. First used for v8, 14 Oct 2026.
2. Before: `node tests/verify-edge-deploy.mjs --scan` (no control characters).
3. After: read the function back and run
   `node tests/verify-edge-deploy.mjs <readback.json> <commit>`. Every file must
   be IDENTICAL. Any DIFF: redeploy the last good version immediately.
4. Record version, ezbr hash and the result in BUILD-NOTES.

### Live site — GitHub Pages from `main`

There is no `.github/workflows` directory in this repo. GitHub Pages serves the
`main` branch directly, so **every file committed to `main` is publicly
readable** at `portal.keywellness.co.bw` — `.assetsignore` does not apply there. The SQL
files and internal docs on `main` are readable today.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Plain HTML, CSS, JavaScript — no framework |
| Auth | Supabase Auth (email + password) |
| Database | Supabase (PostgreSQL) |
| Charts | Chart.js v4.4.0 (CDN) |
| Fonts | Inter + DM Mono (Google Fonts) |
| Bookings | FormSubmit.co → wellness@keywellness.co.bw |
| Live hosting | GitHub Pages, served directly from the `main` branch (no Action) |
| Test hosting | Cloudflare Worker with static assets, built from `dev` |

---

## File Structure

```
keywellness-portal/
├── index.html                    ← Main portal (auth, dashboard, all core views)
├── admin.html                    ← Key Wellness admin (users, bookings, advisors, organisations, roles, org reports)
├── employer.html                 ← HR / employer organisation dashboard
├── advisor.html                  ← Advisor portal (clients, assessments, session diary)
├── wellness_assessment.html      ← 8-dimension financial wellness assessment
├── budget_planner.html           ← Monthly budget builder (50/30/20)
├── expense_tracker.html          ← Daily expense logging
├── goal_planner.html             ← SMART financial goals tracker
├── net_worth_tracker.html        ← Assets vs liabilities tracker
├── debt_management_planner.html  ← Debt management planner
├── dti_calculator.html           ← Debt-to-income calculator
├── retirement_calculator.html    ← Retirement projection tool
├── financial_stress_tracker.html ← Fortnightly stress logging
├── loan_calculator.html          ← Loan repayment calculator
├── investment_calculator.html    ← Investment growth projector
├── affordability_calculator.html ← Purchase affordability checker
├── rent_vs_buy.html              ← Rent vs buy comparison
└── CLAUDE.md                     ← This file
```

---

## Supabase Configuration

```javascript
const SUPABASE_URL = 'https://tarmpqxsabbehgjaonfz.supabase.co';
const SUPABASE_KEY = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...'; // anon key — safe for frontend
```

### Supabase Tables (already exist)

| Table | Purpose |
|---|---|
| `profiles` | User profile data (name, age group, income range, goals) |
| `assessments` | Assessment results (score, category scores, answers) |
| `checkins` | Monthly check-in scores and notes |
| `badges` | Earned badge IDs and total points |
| `emergency_fund` | Emergency fund targets and progress |
| `bookings` | Coaching sessions — member-booked and advisor-scheduled |
| `advisors` | Advisor roster (email-keyed, like `employers`) |
| `advisor_clients` | An advisor's caseload; `member_user_id` is nullable |
| `advisor_notes` | Private advisor working notes |

### Important Data Gap
The 13 tool pages (budget, goals, net worth, etc.) currently save data to **localStorage only** — not Supabase. This means data is lost if a user switches devices. Migrating tool data to Supabase is a priority before real client onboarding.

---

## Design System

### Colours
```css
--navy: #1a2744        /* Primary — sidebar, headers */
--navy-light: #243360  /* Hover states */
--gold: #c8973a        /* Accent — CTAs, highlights, brand */
--gold-light: #e8b85a  /* Gold hover */
--cream: #f5f0e8       /* Page background */
--cream-dark: #ede7d9  /* Card backgrounds, inputs */
--white: #ffffff       /* Card surfaces */
--green: #2d8a4e       /* Positive values, success */
--red: #c0392b         /* Negative values, errors */
--orange: #e67e22      /* Warnings, medium risk */
--text: #1a2744        /* Body text */
--muted: #6b7280       /* Secondary text, hints */
--border: #ddd6c8      /* Borders, dividers */
```

### Typography
- **Body:** Inter (400, 500, 600, 700)
- **Numbers/Code:** DM Mono (400, 500) — class `.mono`

### Spacing & Radius
```css
--radius: 12px      /* Cards */
--radius-sm: 8px    /* Buttons, inputs */
--shadow: 0 2px 12px rgba(26,39,68,.10)
--sidebar-w: 240px
```

### Component Patterns
- **Cards:** `.card` — white background, 24px padding, border-radius 12px, shadow
- **Buttons:** `.btn .btn-primary` (gold), `.btn-navy` (navy), `.btn-outline` (bordered)
- **Form fields:** `.field` with label + input, gold focus border
- **Stat boxes:** `.stat-box` with coloured left border
- **Progress bars:** `.progress-bar` + `.progress-fill` (gold fill)
- **Notices:** `.notice-gold`, `.notice-green`, `.notice-red`

---

## Navigation Structure

```javascript
const NAV = [
  { id:'dashboard',   icon:'🏠', label:'Dashboard' },
  { id:'assessment',  icon:'📋', label:'Assessment' },
  { id:'learn',       icon:'📚', label:'Learn' },
  { id:'tools',       icon:'🛠️',  label:'Tools' },
  { id:'emergency',   icon:'🆘', label:'Emergency Fund' },
  { id:'checkin',     icon:'✅', label:'Check-in' },
  { id:'progress',    icon:'📈', label:'Progress' },
  { id:'booking',     icon:'📅', label:'Book Session' },
  { id:'my-bookings', icon:'🗓️', label:'My Bookings' },
  { id:'badges',      icon:'🏆', label:'Badges' },
  { id:'profile',     icon:'👤', label:'My Profile' },
];
```

Navigation is hash-based: `window.location.hash = '#dashboard'`

Views are registered in the `VIEWS` object: `VIEWS['dashboard'] = function() {...}`

---

## Badge & Points System

14 badges defined in `BADGE_DEFS`. Award with `awardBadge('badge_id')`.
Points saved to Supabase `badges` table via `saveBadges()`.

| Badge ID | Trigger |
|---|---|
| `first_login` | Completes onboarding |
| `first_assessment` | Completes first assessment |
| `high_scorer` | Overall score ≥ 75 |
| `ef_started` | Opens Emergency Fund |
| `ef_halfway` | Emergency fund 50% funded |
| `ef_complete` | Emergency fund 100% funded |
| `check_in_1` | First monthly check-in |
| `check_in_3` | 3 check-ins completed |
| `booked_session` | Books a coaching session |

---

## Key Functions Reference

```javascript
go('view-name')           // Navigate to a view
openTool('filename.html') // Open a standalone tool page
awardBadge('badge_id')    // Award a badge + points
showToast('message')      // Show bottom toast notification
scoreBand(score)          // Returns { label, cls, color } for a score
svgGauge(score, color)    // Returns SVG gauge HTML
fmtDate(isoString)        // Format date to "16 Jun 2026"
loadAllData()             // Reload all user data from Supabase
saveUser()                // Save state.user to Supabase profiles
saveBadges()              // Save badges + points to Supabase
loadEF() / saveEF(data)   // Emergency fund Supabase read/write
```

---

## Coding Rules

1. **No frameworks** — plain HTML, CSS, JavaScript only
2. **No external libraries** beyond what is already imported (Supabase, Chart.js)
3. **Mobile first** — sidebar hides on mobile, bottom nav shows instead (breakpoint: 768px)
4. **Follow existing patterns** — new views go in `VIEWS['name'] = function() {...}`
5. **New tool pages** follow the same standalone HTML pattern as existing tools
6. **Currency** always formatted as BWP Pula — use `P` prefix (e.g. P4,500)
7. **Always test on dev branch** before merging to main
8. **Commit messages** should be clear and descriptive

---

## Git Workflow

```bash
# Start a session
git checkout dev
git pull origin dev

# After making changes
git add .
git commit -m "Brief description of what changed"
git push origin dev
# → triggers a Cloudflare Worker build. CONFIRM IT WENT GREEN — see Deployment

# When ready to go live
git checkout main
git merge dev
git push origin main
# → GitHub Pages live site updates automatically

# Switch back to dev
git checkout dev
```

---

## Priority Build List (in order)

1. **Migrate tool data to Supabase** — budget, goals, net worth, stress tracker, expense tracker all currently use localStorage only
2. **Admin dashboard** — for Key Wellness team to see all users and their wellness scores
3. **Push notifications / email reminders** — monthly check-in reminders
4. **Video content** — replace placeholder "Coming Soon" videos with real content
5. ~~**Advisor portal**~~ — ✅ built. See `docs/build/ADVISOR-PORTAL-HANDOVER.md`

---

## Roles & Interfaces

Four interfaces, all sharing one Supabase project and one auth flow:

| Interface | File | Who gets in |
|---|---|---|
| Member portal | `index.html` | anyone with a `profiles` row |
| Advisor portal | `advisor.html` | a row in `advisors` (matched on email or user_id, `is_active`) |
| Admin | `admin.html` | a row in `admins` (matched on email) |
| HR dashboard | `employer.html` | a row in `employers` (email or user_id) |

Roles are **table membership, not a column**. A person can hold several —
`france@keywealth.co.bw` holds member + advisor + admin.

**Do not reintroduce hard redirects in `index.html`.** Routing goes through
`kwRouteByRole()`, which offers a choice to multi-role staff and stores it in
`sessionStorage` under `kw_interface`. Single-role staff still route straight
through, and plain members are never interrupted.

`bookings` is the single source of truth for sessions. Anything that creates a
session — member booking, advisor scheduling — must write there, or it will not
appear on the member's side and will not count in organisation utilisation
reporting.

**Onboarding a client company** is now entirely in the admin dashboard — no SQL
editor. The **Organisations** tab has three sub-tabs: *Organisations* (create the
org + invite code), *Companies & Sites* (the `org_units` tree), *Departments*
(each unit's `unit_departments` list, pasted or copied from another unit). Then
**Roles & Access** grants their HR manager, and the invite code goes to the
employer. All of it writes through admin-gated `SECURITY DEFINER` RPCs —
`organizations`, `admins` and `employers` stay SELECT-only under RLS.

**`org_units` is exactly two levels — company → site — and that is load-bearing.**
`kwUnitLabel()` reads a leaf's parent as the company and the leaf as the site;
members can only ever pick a leaf; a company with sites reports as a combined
multi-site view and shows no departments; and an active site under a closed
company is invisible in the picker. The `admin_unit_*` RPCs enforce all four.
Do not write to `org_units` directly (its `org_units_admin_all` RLS policy
predates the RPCs and bypasses every one of those guards).

**Departments belong to one unit, and closing one strands its members.**
`_dept_metrics()` counts members of *active* departments plus an Unassigned
bucket of `department_id IS NULL` — a member on a *deactivated* department is in
neither and vanishes from the department breakdown. Use
`admin_dept_reassign_members()` before closing. Same warning as `org_units`:
`unit_departments_admin_all` lets you write to the table directly and skip every
guard, so go through the `admin_dept_*` RPCs.

**The suppression floors are for the EMPLOYER, not for us.** Base-5 and the
<3 cell floor exist so a report handed to HR cannot name a person. Key
Wellness already holds the individual records, so a floor applied to admin
protects nobody. Every aggregate RPC therefore takes `p_client_safe`:
`admin_org_indicators`, `org_report_data`, `org_report_company_breakdown`,
`org_report_department_breakdown`. Non-admins are forced to `true` inside
each function, so an HR caller passing `false` still gets the floored
payload. **`publish_org_report` always passes `true`** — an admin may read
an org unsuppressed; what reaches the employer never is. The Users-tab
banner uses `admin_org_summary()`, not `org_overview()`, which keeps its
floors for the HR dashboard it was written for.

The exception is **psychosocial, which is floored for everyone, always** —
`theme_counts()` has no internal view, decided 25 Aug. Do not add one.

**A habits check is not a wellness score, and reporting knows the difference.**
P0-3 replaced the 16-figure assessment with an 11-question habits check, and
P0-4 stopped *showing* a score until the four sources behind it exist. That gate
stopped at the screen: the score was still written to `profiles.live_score` and
still read by five reporting functions, so a figure too provisional to show its
owner was averaged into their employer's report. `supabase_habits_only_reporting.sql`
(B1) closes it. One predicate, spelled identically in all five so it can be
grepped:

```sql
coalesce((<answers>->>'_habits_only')::boolean, false) and <profile>.live_score is null
```

Nulling `live_score` alone is never enough — every one of those functions falls
back to the assessment's own `score` or `cat_scores`, which on a habits-only row
is exactly the number that must not be reported.

Three things this deliberately keeps. **`goals` and `income` survive the cut** —
they are habit questions end to end and mean the same on either kind of row.
**Engagement still counts them**: `completed_assessment`, `assessed` and the
activation funnel are unchanged, and the new `engaged_not_scored` is what keeps
"has not given us enough to score" apart from "never showed up". **A pre-P0-3
assessment keeps its score indefinitely** — those members gave their figures
inside the assessment, and 28 live profiles depend on it.

`profiles.picture_sources` (0–6) is written by `persistLiveWellness()` on every
dashboard pass, gate met or not, and feeds `org_overview`'s `completeness` block.
**`index.html` has exactly one definition of the six sources, `kwPictureSources()`,
and both the dashboard checklist and the server-side gate read it.** Do not add a
second — the checklist the member reads and the rule their employer's report
obeys have to be the same rule.

**The budget carries a payslip, and nothing in it is budgeted.** Phase C added
an optional "From your payslip" block to `budget_planner.html`: gross pay, PAYE,
pension, medical aid, loan repayments deducted from salary, other deductions.
**None of it is added to `calcTotals()`** — it describes money the member never
had the chance to allocate, so budgeting it would double-count it against the
pay they actually received. It writes `gross_income` (its first real writer) and
`payslip_*` via `supabase_payslip_figures.sql`.

Three consumers depend on the split, and each is a claim that was wrong before:

- **`monthly_debt` = budget `debt_min` + `payslip_loan_deductions`.** A loan
  repaid off the salary used to be invisible, so a member repaying P3,000 at
  source read as having no debt and got a clean DTI.
- **`retirement_contribution` is the VOLUNTARY allocation, `payslip_pension` is
  the deducted one, and Retirement adds them.** `_RET_MAPPINGS` used to map
  `monthlyContrib` to `monthly_savings` — every savings category — so a member's
  emergency fund and goal savings were prefilled back as their retirement
  contribution. Keep the two apart: Phase E needs them separate.
- **`payslip_medical` unions into the cover set; it never adds to the cover
  COUNT blindly.** The count moves only when `answers._insCovers` says medical
  was not already ticked. Without that set (pre-Phase-C rows) the count is left
  alone and only the advice changes — an undercount asks a question, an
  overcount makes a claim.

**Phase D.3: the payslip FILLS the net row; it never becomes a second home.**
What is left after the payslip deductions is written into the net-pay row's
`amount`, and the row carries `src: 'payslip' | 'typed'` (absent = a pre-D.3
row: typed if it has a figure, fillable if empty). Everything downstream keeps
reading that `amount` unchanged. **A typed figure is never overwritten** — the
member is offered "Use that figure" instead — and `syncNetFromPayslip()` runs
only on a payslip edit, never on load. The "Update your shared profile?" prompt
is held while focus is in the payslip card or the net row (`kwSyncHeld()`), so
a half-entered payslip is never offered as `net_income`. Copy-to-next-month
carries `payslip` and `fs_mode`. Hints and first-budget prompts are guidance
(`.kw-guide`, shown on `:focus-within`); switches, tag status and the four
payslip double-count warnings (`KW_PAYSLIP_WARN`) are state.

**The budget's phone layout (560px and under) reorders, it does not re-render.**
Row label wrappers (`.bva-name`, `.inc-name`) become `display: contents` and
`order` places their children; guidance and payslip warnings come LAST so that
showing one never moves the field being typed in. Keep any new line under a
category inside `catMeta()` with the right class (`.kw-guide` for guidance,
anything else is state) or it lands in the wrong place on a phone. Desktop
geometry is pinned by test 213.

**`_insCovers` goes in `answers`, never in `cat_scores`.** HR's report walks
`cat_scores` with `jsonb_each` and casts every value to numeric to band it; an
array there raises at query time inside `_org_report_period_data`. `answers` is
free-form and SQL reads only `_habits_only` from it.

**`debt_extra` is not savings.** It sits in the budget's Savings & Investments
expense GROUP — a budgeting convention the 50/30/20 chart keeps, via
`savingsGroupAmt` — but money going to a creditor is not saving. `savingsAmt`,
`monthly_savings`, `_SAVINGS_CATS` (index.html), `KW_SAVINGS_CATS`
(budget_planner) and `SAV_CATS` (wellness_assessment) all exclude it and all
agree. Do not re-add it to any of them.

**The net-pay row is matched by `KW_NET_ROW_RE`, which keeps the old spelling.**
Phase C renamed the income line to "Paid into your bank account each month (net
pay)". Every budget saved before that carries "Salary (take-home)"; matching
only the new wording silently stops writing `net_income` for those members with
the tool still appearing to work.

**A successful Calculate is a save.** `dti_calculator` and
`affordability_calculator` both prefill everything they need, so a member can
complete them without typing — and both used to save only on an explicit edit,
leaving no `tool_data` row and never flipping the dashboard source. Both now
call their save from `calculate()`, and both carry a one-offer guard
(`_debtOffered`, `_affOffered`) so a declined profile prompt is not put again.
`loan_calculator` and `rent_vs_buy` cannot reach a result without an input
event, so they are fine — **but prefill either of their required fields and the
dead end comes back.**

**Categories are placed by BUCKET, not by group** (Phase D, approved 16 Sep
2026 — `docs/phase-d-category-model.md` is the specification, and every hint,
first-budget prompt and advice sentence in `budget_planner.html` is verbatim
from it). `group` decides only where a line is drawn on screen; `bucket`
(`need` / `want` / `save` / `null`) is what `calcTotals()` and the 50/30/20 bars
read. Before this the bars read the group, so the Other group — Giving,
Miscellaneous and every custom line — was in the expense total and in **no bar**,
and the three bars never added up to what the member spends.

**The category model lives in `kw-categories.js`, and both pages load it.**
`budget_planner.html` and `expense_tracker.html` are standalone pages, so the
only way to have one list rather than two copies of one list is a shared
script. Before Phase D.2 the tracker carried its own 13 expense and 5 income
categories which did not match the budget's — "Education" here was "Child /
Education" there, one "Savings" bucket was six lines, "Family & Gifts" was two
— so a member who logged daily spending and kept a budget had two category
models and no way to compare them. **Add a category there, not in either page.**
The budget keeps thin aliases (`EXPENSE_GROUPS = KW_EXPENSE_GROUPS` and so on)
so its existing names still work.

**The tracker colours by GROUP, not by category** (`catColor()` / `catIcon()`
over `KW_GROUP_OF`). Budget categories carry no icon or colour, and inventing
28 of each would be 28 more things to keep in step; a donut showing Needs /
Wants / Savings proportions is also the more useful chart.

**Its dropdown floats the member's six most-used to the top**, with the rest in
the budget's own groups. The tracker is the one tool used daily, on a phone,
and the shared list has 28 expense categories where it used to have 13.

**The D.2 migration is stamped on the PAYLOAD, not the device**
(`catModel: 'phase-d'`), and runs inside `load()`. The Supabase restore
overwrites localStorage wholesale, so a row saved before D.2 can land on a
device that has already migrated; stamping the payload means it is migrated
when it arrives. **It never deletes a transaction** — an id the map does not
know keeps its id and renders as "Uncategorised (was: …)". Losing a member's
logged spending to a category rename is not an acceptable failure, and filing
it under Other would be inventing a fact about their money.

**`bucket: null` means "not told yet", and is never guessed.** An untagged line
stays in the total and in no bar, `calcTotals()` returns it as `untaggedAmt`,
and the page says so. Defaulting it to Wants would file a member's tithe as
discretionary spending; defaulting to Needs would inflate a figure their
employer's report reads.

**The three-way question fires from the autosave, never mid-entry, and a
dismissal is not a "no"** — the line stays untagged and is asked again on the
next save. Only custom lines and `gifts` / `misc` may be tagged
(`TAGGABLE_BUILTINS`); every other built-in is fixed, because a member
re-tagging `housing` as a Want produces figures nothing downstream can reason
about.

**`savingsOf(b)` is the one definition of saving**, mirrored by
`kwBudgetSavings()` in `index.html` and the `SAV_CATS` block in
`wellness_assessment.html`. It is `emfund + retirement + invest + goals +
motshelo`, plus any line the member has tagged `save` themselves. Never
`moraka` (a farm's running costs), never `debt_extra` (money going to a
creditor), never `payslip_pension` (it never reached them to be allocated).
`motshelo` joined 16 Sep: members who save through a group were being told they
save nothing. `savingsGroupAmt` is **retired** — the third bar is the `save`
bucket and is labelled "Savings & extra debt repayment", so the two figures no
longer need separating.

**Advice is ranked before it is capped.** `renderAdvice()` shows ten of what it
builds, and the Phase D sentences were being appended last — so the member with
family support, a motshelo and a cattle post, the member the model was written
for, never saw a single line written for them. Surplus/deficit ranks first, the
acknowledging lines second, generic guidance last. **Mark any new line
`kw_phase_d` if it must survive the cap.**

**Advice never names a Need, Giving, family support, contributions or a custom
line in a cut or deficit sentence.** `cuttableWants()` is the only source of a
nameable line. The deficit sentence states the shortfall, names the single
largest Want only when that one line could close it, and otherwise says the gap
sits in fixed costs and offers a coach — naming nothing. There is a test per
branch; keep it.

**`kw_fn_backup` holds the pre-change bodies and is the rollback's only source.**
Restoring `_org_report_period_data` or `_dept_metrics` from disk would undo the
M3 split; the rollback restores from this table instead. RLS on, no policies, no
grants beyond `postgres` / `service_role`. Do not drop it.

**`_org_report_period_data` and `_dept_metrics` are NOT what their files
say.** M3 Part 2 rewrote them in place via `pg_get_functiondef` to count
`service_line = 'financial'` only. Re-running
`supabase_org_report_data_v4.sql` or `_v5_departments.sql` would undo that
and put counselling bookings into HR's session totals. Those two files are
HISTORY. Patch these functions the way M3 and
`supabase_admin_internal_view.sql` do — read the live definition, substitute,
assert the split survived — or regenerate the canonical file from the live
body first.

**Deleting an account goes through `admin_user_delete()`, never by hand.**
Twenty-one foreign keys point at `auth.users` with ON DELETE NO ACTION, two are
not named `user_id` (`actions.owner`, `work_plans.authored_by`), and two tables
reference a user with **no key at all** (`tool_data`, `ai_chat_usage`) — those
do not block the delete, they orphan silently. So references are found by
sweeping `pg_constraint` at call time, and `_admin_user_delete_plan()` says what
each one means: `member` and `grant` are deleted, `unlink` keeps the row and
nulls the link, `reassign` repoints to the admin doing the deleting. **Anything
the plan does not classify is a blocker, not a guess** — add a table with a new
FK to `auth.users` and the delete refuses, naming the column, until somebody
decides which of the four it is. Add it to the plan in the same migration.

Deleting is not the same as revoking: a caseload row (`advisor_clients`,
`counsellor_clients`) is kept and unlinked, and an advisor or counsellor roster
row is closed (`is_active = false`, `user_id = null`) rather than removed,
because it anchors that person's caseload and notes.

**`support_actions` carries `actor_email` / `target_email` and both its keys are
ON DELETE SET NULL.** Before that, an admin who had ever used the Support screen
could not be deleted at all — the row cannot be removed, `actor` could not be
nulled, and repointing it would be a lie about who acted. The trail now keeps
the address a human reads and loses only the uuid. Nothing amends or removes a
row, and `supabase_admin_delete_user.sql` §6 asserts the delete path cannot
start to.

**`supabase_support_audit.sql` on disk is STALE**: it still gates `support_log()`
and `support_recent()` on `is_ops_admin()`, which M4a deleted. Re-applying that
file, or copying those bodies out of it, creates a function that only fails when
somebody clicks. Read the live definition before transcribing either one.

**A new function is callable by everyone until you REVOKE it.** Postgres grants
`EXECUTE` on every new function to `PUBLIC`, so `anon` and `authenticated` can
call it whether or not you wrote a `GRANT`. Declining to write one locks
nothing. This matters because `SECURITY DEFINER` runs as `postgres` and
therefore bypasses RLS — an ungated helper is a public read of the whole table.

Phase 1 shipped `_org_indicator_counts()` commented as "internal helper: not
granted to authenticated". It was reachable by `anon`, and returned a named
organisation's indicator counts — bases below the suppression threshold
included — to anyone holding the published anon key. Fixed 2026-08-24 by
`supabase_org_account_phase1a_lock_internal_helpers.sql`.

So: **every `_`-prefixed `SECURITY DEFINER` helper needs an explicit
`revoke execute ... from public, anon, authenticated;` in the same migration
that creates it.** The gated RPC that calls it still works — it is
`SECURITY DEFINER` owned by `postgres` and reaches the helper as its owner,
regardless of the caller. `_dept_metrics` and the Phase 1 helpers are the
reference: their ACL should read `postgres=X/postgres | service_role=X/postgres`
and nothing more.

Two things this rule does *not* cover. Pure helpers with no data access
(`kw_dti_band`, `kw_threshold`) are fine left public. And a top-level RPC is
gated by the check *inside* it (`is_admin()`, `is_team_lead()`,
`current_advisor_id()`, `hr_unit_in_scope()`), not by its grant — those are
deliberately granted to `authenticated`. A full sweep on 2026-08-24 found no
other ungated helper; re-run it after adding any phase:

```sql
-- SECURITY DEFINER functions reachable by anon/authenticated with no gate
select p.proname, pg_get_function_identity_arguments(p.oid) as args
  from pg_proc p join pg_namespace n on n.oid = p.pronamespace
 where n.nspname = 'public' and p.prokind = 'f' and p.prosecdef
   and pg_get_function_result(p.oid) <> 'trigger'
   and (has_function_privilege('anon', p.oid, 'EXECUTE')
     or has_function_privilege('authenticated', p.oid, 'EXECUTE'))
   and not (p.prosrc ~* '\mis_admin\M|\mis_team_lead\M|\memployer_org\M|\mis_advisor\M|\mcurrent_advisor_id\M|\mhr_unit_in_scope\M|\mcan_manage_advisor\M|\mis_staff\M|\mis_psychosocial_admin\M|\mis_counsellor\M|\mcurrent_counsellor_id\M|\mis_clinical_lead\M'
         or p.prosrc ~* 'auth\.uid\(\)|auth\.jwt\(\)')
 order by p.proname;
```

**Four functions are expected in that sweep's output and are not holes.** The
back-compat overloads `org_report_data(uuid,date,date)`,
`org_report_data(uuid,date,date,uuid)`,
`org_report_company_breakdown(uuid,date,date)` and
`org_report_department_breakdown(uuid,date,date,uuid)` are thin delegators to
the 5-argument `p_client_safe` forms added by
`supabase_admin_internal_view.sql`. The authz check lives in the callee, so
their own source names no gate and the regex cannot see it. They are revoked
from `public, anon` and granted only to `authenticated`; an anon caller cannot
reach them, and an authenticated non-admin, non-employer caller gets
`not authorised` from the function they delegate to. Each body is a single
`select` that passes `p_client_safe := true` literally, so these four are
client-safe **by construction** — they cannot return the internal view to
anybody, admin included. Verified 28 Aug 2026.
**If any of the four ever gains a body of its own, it needs its own gate** —
delegation is the only reason this is safe.

**Four more rows are expected and are also not holes.** Each was read in full on
2 Sep 2026:

- `kw_is_over_indebted(numeric)` — pure arithmetic over `kw_dti_band()` and
  `kw_threshold()`. Same class as those two: no table is touched.
- `kw_line_is_confidential(text)` — reads one `service_lines` config row and
  fails closed (`coalesce(..., true)`). Returns a fact about a service line,
  never about a person.
- `verify_invite_code(text)` — deliberately anon-callable; signup needs it
  before a session exists. Returns only whether *some* active organisation holds
  that code, never which one.
- `kw_unit_label(uuid)` — returns "Company — Site" for a unit id the caller
  already holds. No member data, and unit ids are uuids, so the output is not an
  enumeration route.

Same condition as the delegators: **if any of these grows a body that reads
member data, it needs a gate.**

So ten rows are expected in total — the four delegators above, these four, and
`kw_dti_band` / `kw_threshold` from the pure-helper note below. **A sweep
returning anything else is a finding.** Keep this list current: a row nobody can
account for is how the sweep stops being trusted.

**The gate list in that regex is part of the rule, not decoration.** A function
gated by a name the regex does not know is reported as ungated, and the next
person either "fixes" a false positive by revoking a grant the page needs, or
learns to ignore the sweep — which is worse. `is_staff` was added by M5;
`is_ops_admin` was added by the support work and **removed by M4a** — it
conflated three separate ideas and its replacement is `is_psychosocial_admin`;
`is_counsellor`, `current_counsellor_id` and `is_clinical_lead` are listed
ahead of M3 so the sweep stays honest the day they land. **Add any new gate
here in the same migration that creates it.**

---

## Vault Logging — Always Do This

At the end of **every** session, before reporting the task complete, write a
short entry to the knowledge vault. Do this automatically — do not wait to be
asked.

| What you produced | Where it goes |
|---|---|
| An architectural or design decision (why a table, RPC, gate, or flow is shaped the way it is) | `/workspace/vault/keywellness-portal/decisions/` — one dated markdown file per decision |
| An unresolved issue, risk, or gap you found but did not fix | `/workspace/vault/keywellness-portal/open-issues.md` — append a dated bullet |

Keep entries short — what changed or what is wrong, and why it matters to the
next person. A decision entry should record the option chosen *and* the ones
rejected; an open issue should say what breaks if nobody acts on it.

Then commit and push the vault. It is a **separate repository** from this one,
so its commit is separate from the portal commit:

```bash
cd /workspace/vault
git add .
git commit -m "log: <short description>"
git push
```

If a session produced neither a decision nor an open issue, say so rather than
inventing an entry — but that is rare, and the default is to write one.

---

## What NOT to Do

- Do not change the Supabase URL or anon key
- Do not add npm packages or build tools — this is a static HTML site
- Do not modify `main` branch directly
- Do not merge into `dev` without confirming your branch was cut from `dev` — see Branch Rules
- Do not change the colour system without updating all references
- Do not break the existing auth flow in index.html
- Do not reintroduce `window.location.replace()` role redirects in index.html — use `kwRouteByRole()`
- Do not give advisors direct RLS read access to `profiles` / `assessments` / `checkins` — member financial data goes through the consent-gated RPCs only
- Do not assume an internal SQL helper is private because you did not `GRANT` it — Postgres gives `EXECUTE` to `PUBLIC` by default. Every `SECURITY DEFINER` helper needs an explicit `REVOKE` (see Roles & Interfaces)
- Do not create a separate table for advisor sessions — they belong in `bookings`
- Do not use `localStorage` for new features — use Supabase instead
- Do not hand-write account-deletion SQL — use `admin_user_delete()` (Users tab → Delete). A one-off script misses the two tables that have no foreign key and silently orphans them
- Do not copy `support_log()` / `support_recent()` out of `supabase_support_audit.sql` — that file is stale and still calls the deleted `is_ops_admin()`
- Do not write a wellness score to `profiles.live_score` for a member who has not met the four-source gate, and do not compute that gate anywhere but `kwPictureSources()` — see Roles & Interfaces
- Do not add anything from the payslip block to the budget's income or expense totals, and do not put `_insCovers` (or any array) in `cat_scores` — see Roles & Interfaces
- Do not count `debt_extra` or `moraka` as savings anywhere, and do not guess a bucket for an untagged line — see Roles & Interfaces
- Do not name a Need, Giving, family support, contributions or a custom line in any cut or deficit advice
- Do not add a category to `budget_planner.html` or `expense_tracker.html` — the list is `kw-categories.js`, and a category in one page only is the defect Phase D.2 removed
- Do not drop `kw_fn_backup` — it is the only copy of the pre-B1 function bodies
- Do not end a session without writing a vault entry — see Vault Logging above
