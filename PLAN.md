# Tim's Learning Plan — AI Commercial Leader Track

**Goal:** Become a technically strong AI commercial leader who understands
conceptually how things get built — differentiated from simple GenAI users.

**Method:** Learn by building. Each session ends with something working, plus
the "boardroom layer" — the concepts, trade-offs, and cost implications.
All jargon gets defined in glossary.md as we go.

**How to resume:** In a new Claude conversation, say:
"Read PLAN.md in my Claude project folder and continue where we left off."

---

## Roadmap & status

### ✅ Session 1 — Run a website locally (DONE)
Built index.html, served it with `python3 -m http.server 8000`, viewed at
localhost:8000, edited with TextEdit, learned the edit → save → refresh loop.
Key concepts: terminal, localhost, ports, what a server actually is.

### ✅ Session 2 — Git (DONE)
Turned the project into a git repo (`git init`) and learned the snapshot loop:
edit → `git status` → `git diff` → `git add` → `git commit`. Made two commits
(initial commit of all three files; then a fix to a broken SMH link). Read
history with `git log --oneline`. Set global name/email for commits.
Key concepts: repo, commit, staging, diff, HEAD/branch, main.

### ✅ Session 3 — GitHub (DONE)
Pushed the repo online. Created a free github.com account (username:
iamtimbrown), made an empty public repo named `iamtimbrown.github.io`,
connected it with `git remote add origin`, and pushed with `git push -u origin
main`. Hit the auth wall (passwords no longer work) and generated a personal
access token to authenticate. Repo now lives at
github.com/iamtimbrown/iamtimbrown.github.io.
Key concepts: remote, origin, push/pull, personal access token, source of truth.

### ✅ Session 4 — Deploy (GitHub Pages) (DONE)
Confirmed the site is live at https://iamtimbrown.github.io — a real, shareable
URL serving the homepage (verified it loads; SMH link works). Pages was already
enabled (source: main / root); the Save button was greyed out because nothing
needed changing. Learned that the Session 3 `git push` auto-triggered the deploy.
Key concepts: going live (localhost vs. public), environments (dev/staging/prod),
CI/CD (a push to main auto-builds and publishes).

### ✅ Session 5 — Call Claude from code ⭐ the AI layer begins (DONE)
Wrote call_claude.py — a Python script that calls the Claude API and prints the
reply plus token usage. Set up a Console account with $5 credit, generated an
API key, installed the anthropic SDK (pip3). First call succeeded: sent a prompt
about "what is an API," got a reply back, used 25 input + 78 output tokens.
Key handling: key lives in key.txt, which is gitignored (secrets never in code).
Learned the hard way that the clipboard is a single slot — copying commands and
copying the key clobber each other; TextEdit (plain text) is the reliable way to
get a key into a file.
Boardroom layer: tokens are the billing unit (in + out × per-model price); AI
COGS scale with usage (unlike normal software); model choice (Haiku vs Opus) is a
cost lever; context window caps tokens-per-call.

To run again: cd ~/Documents/"Claude project" then python3 call_claude.py
(the script reads the key from key.txt automatically — no read/export needed).

TODO next session: delete the leftover "key . txt.rtf" file (it holds the key;
gitignored so safe, but trash it for tidiness). Consider making the key a
permanent env var later instead of a file.

### ✅ Session 6 — Build an agent (tool use) ⭐ agents begin (DONE)
Wrote agent.py — our first agent. Gave the Haiku model two tools (read_file,
fetch_url) and a goal: "compare my live homepage to my local index.html." The
model decided on its own to fetch the live page, read the local file, then
compare — we never scripted the order. Saw the loop print step by step:
model → tool call → result → model, until stop_reason flipped from "tool_use"
to "end_turn".
Key mechanics: the agent LOOP (a messages list we call the model against
repeatedly), tool definitions (name + description + input_schema — the
description is how the model decides when to use a tool), and the
tool_use / tool_result pair that carries each step (matched by id).
Boardroom layer: "agentic" is just that loop, no magic. Demo vs. product —
making it work ONCE is easy, making it reliable on messy inputs is the whole
job (guardrails, step limits, permissions, evals). And agents multiply token
cost: each loop step is a separate metered call, and tool outputs re-enter as
input tokens — so step limits and cheap-model routing are cost levers.

To run: cd ~/Documents/"Claude project" then python3 agent.py

### ✅ Session 7 — Make the agent reliable (guardrails + evals) (DONE)
Hardened agent.py into agent2.py — same loop, made trustworthy. Added: a STEP
LIMIT (while step < MAX_STEPS = 8) so it can never loop forever; DEFENSIVE tools
that catch errors and return an "ERROR:" string fed back to the model, so a
broken source doesn't crash the run; and output TRIMMING (4000 chars) to keep
token cost bounded. Gave it a real task — summarise 3 web sources where one URL
is deliberately broken — and it degraded gracefully (summarised the 2 that
worked, flagged the 1 that failed). Then wrote a first EVAL: 3 automatic PASS/
FAIL checks on the run (finished within limit? produced an answer? flagged the
dead source?). Verified the guardrails with mocks before running.
Boardroom layer: demo→product = reliability engineering; guardrails contain a
model you don't fully trust; evals let you say "reliable" with a number, and
they gate shipping. LLM-as-judge = the scalable eval grader (noted for later).

To run: cd ~/Documents/"Claude project" then python3 agent2.py
(agent.py, the Session 6 demo, is kept alongside for comparison — git diff them.)

### 📚 Side thread (during Session 6) — AI infrastructure economics
Sparked by a role description phrase: "GPU capacity, inferencing costs, model
deployment architectures." Worked it all the way down the stack. Everything is
written up in glossary.md (sections: infra economics; RAG vs. fine-tuning;
self-hosting & open vs. closed; the infrastructure stack). Visual companion:
ai-infrastructure-stack.html (also published as a Claude artifact). Covers:
inference vs. training, GPU capacity, deployment architectures, build-vs-buy =
cloud-vs-on-prem, sovereign cloud spectrum, open-weight vs. closed + weights,
neoclouds (own GPUs, colo not concrete, debt/circular financing), colocation
operators + PE ownership, and power as the binding constraint.

### ✅ Session 8 — Ship a useful agent (deploy on a schedule) (DONE)
Built digest.py — a morning-brief agent that fetches 7 RSS feeds (AI + markets,
tuned to Tim's holdings: big tech, semis, storage/memory), has Sonnet write a
structured brief (Top Story + AI Research/Business/Policy + Markets Holdings/Macro,
with clickable links), and DELIVERS it two ways: writes digest.html (published at
iamtimbrown.github.io/digest.html) and emails it via Gmail SMTP. Same agent loop +
guardrails as agent2.py, plus a model fallback (Sonnet -> Haiku). Then DEPLOYED it
on GitHub Actions (.github/workflows/digest.yml): runs daily at 07:00 SGT
(cron "0 23 * * *" in UTC) on GitHub's servers, laptop closed, and auto-commits the
new digest.html back to the repo. Secrets (API key, Gmail app password) live in
GitHub Secrets; locally in gitignored key.txt / secrets.env.
Key concepts: deployment, environment variables, secrets management, app passwords +
token scopes (least privilege), SMTP, cron, GitHub Actions (workflow/runner/triggers/
permissions), YAML, RSS + source diversity, model choice as cost lever + fallback,
"works on my machine" (env/secret parity). All defined in glossary.md.
Debugged live (both great lessons): the PAT needed the `workflow` scope before it
could push the workflow file; and the first cloud run 401'd because the API-key
secret had a stray character — re-pasted cleanly, then went green.

To run locally: cd ~/Documents/"Claude project" then python3 digest.py
To run in the cloud on demand: GitHub -> Actions -> Morning Brief -> Run workflow.

HOUSEKEEPING: Tim's Anthropic API key appeared in screenshots during this session —
consider rotating it (generate a new key in the Console, update key.txt AND the
ANTHROPIC_API_KEY GitHub secret, delete the old key). Not urgent, doesn't affect
anything working now.

### ✅ Session 9 — Build a discovery agent (the Scout) (DONE)
Built scout.py — an AI-ecosystem SCOUT that DISCOVERS rather than summarises. Reads
the thesis + companies already tracked (watchlist.json: 24 starter names across 7
stack layers), searches the live web via Anthropic's built-in web_search tool (biased
to Australia/APAC with user_location), judges what fits and isn't already tracked, and
proposes new companies for approval (a/s/q each). Approved ones are WRITTEN BACK into
watchlist.json — the agent edits its own state. First run: 6 web searches -> 10 real
candidates, 9 kept, heavily Australian (Heidi Health, Lyrebird, Lorikeet, Neara,
BrainChip, Q-CTRL, Appen, Andromeda Robotics, Groq). Watchlist now 33.
Key concepts: Monitor vs Scout, web search as a (server-side) tool, LLM-as-filter,
persistent state (read + write), human-in-the-loop approval, config-vs-engine
separation. All defined in glossary.md.

Resolved at session start (good ops lessons): the daily digest had been silently
FAILING since Oct 17. Root cause was the Anthropic API KEY EXPIRING on Oct 17 (not
credit — the 401 "invalid x-api-key" gave it away). Fixed by minting a new NON-EXPIRING
key and updating the GitHub secret; also topped credit $0.01 -> $35 and enabled
auto-reload so it can't silently die again. New machine (MacBook Air): installed Xcode
command-line tools + the anthropic SDK, put a fresh local key in key.txt.

To run: cd ~/Documents/"Claude project" then python3 scout.py
Files: scout.py (agent), watchlist.json (its state), proposals.json (last run's raw output).

TODO: tracker files (scout.py, watchlist.json) not yet committed/pushed to GitHub —
the local PAT (Session-3 token) expired and needs regenerating first. Not blocking;
Scout runs fine locally.

### ✅ Session 10 — Make the tracker self-running (DONE)
Built ai-tracker/ — its own folder AND its own PRIVATE GitHub repo (the website repo
is public; the watchlist holds private notes; parent .gitignore excludes it).
  - tracker.py — the weekly robot. MONITOR: checks the watchlist in batches of 6 via
    web_search, keeps only material news from the last 7 days (guardrails drop
    off-list / undated / out-of-window / sourceless items), de-dupes against
    monitor_state.json. SCOUT: proposes 5 new names, parks them in pending.json (never
    auto-adds; skips nothing already tracked, pending or rejected). Sends ONE email:
    "What moved" + "New candidates" + health check + run cost. Exits 1 on failure so
    GitHub flags it red. `--dry-run` = no email, no state saved.
  - approve.py — Tim's half: git pull, then a/s/l/q each pending candidate (a -> watchlist,
    s -> "rejected" forever, l -> stays pending), then commits + pushes.
  - scout.py, watchlist.json, proposals.json moved in here; scout.py patched to find
    key.txt / secrets.env in the parent folder.
  - .github/workflows/tracker.yml — Mondays 07:00 SGT (cron "0 23 * * 0" UTC), commits
    its state files back. Secrets needed in the NEW repo: ANTHROPIC_API_KEY,
    GMAIL_ADDRESS, GMAIL_APP_PASSWORD, (optional) TRACKER_TO.
Tested all guardrails with mocks (pause_turn, old/off-list/sourceless news, parse failure,
crashed batch, de-dupe across runs, reject memory). Local git repo initialised + files staged.

Dry runs: #1 $1.69 (6 of 17 weak/wrong sources) -> fixes -> #3 $2.03, 16 items all article-sourced. Fixes: source-quality check + a "second look" sub-editor that re-searches weak-linked items and keeps only verified ones (dropped ones listed in the email); one shared date window w/ 2-day grace; partnerships count for both parties; scout drops subsidiaries of tracked cos in code; added "layoffs or restructuring" signal.
DEPLOYED 5 Nov 2026: new PAT ("laptop push nov-2026", classic, repo+workflow, 90 days —
expires ~3 Feb 2027, regenerate before then); private repo github.com/iamtimbrown/ai-tracker
with 3 secrets (ANTHROPIC_API_KEY, GMAIL_ADDRESS, GMAIL_APP_PASSWORD); pushed; first manual
cloud run went green and the email arrived. Now runs every Monday 07:00 SGT on its own.
Each cloud run commits its state back, so on the laptop always `git pull` before editing
(approve.py does this automatically).

Tidy-ups 6 Nov: Anthropic key ROTATED (new non-expiring key "nov-2026" in key.txt and in both
repos' ANTHROPIC_API_KEY secret; old "digest" key + two expired keys deleted; verified locally
and via a manual Morning Brief run). Both schedules moved off the hour to 06:47 SGT (GitHub was
delaying 7:00 runs to 10-11am). git identity set on the MacBook. Still to do: review the 5
waiting candidates with approve.py.

To run: cd ~/Documents/"Claude project"/ai-tracker then python3 tracker.py --dry-run
Approve candidates: python3 approve.py (same folder)

### ✅ Session 11 — the Opportunity Radar (DONE)
A weekly agent built on the Session 10 tracker (schedule, email, fact-check, de-dupe memory).
Built + DEPLOYED 6 Nov 2026 in its own private repo (opportunity-radar/, gitignored here); runs
Mondays 07:17 SGT. Status,
deploy steps and the parallel "Reinvention" track are in PRIVATE_NOTES.md — kept out of git
because this repo is public. Read that file at the start of the next session.
New concepts: config-driven hunts, fit scoring with code-enforced thresholds, deterministic
filters after the LLM, entity-level de-dupe (company + trigger, not just URL).

✅ Model migration done 6 Nov: digest.py, scout.py (and so tracker.py) moved from
claude-sonnet-4-5 (end-of-life 30 Nov 2026) to claude-sonnet-5-5; tested and pushed in both repos.

### ✅ Session 13 — A database (BUILT 12 Nov — Tim's hands-on part below)
Swapped signals-app/'s storage from one JSON file per profile to SQLite (signals.db, gitignored).
Pages, routes and the form are unchanged; only the layer underneath moved.
  - db.py — all the SQL. SCHEMA with 3 tables: users (slug UNIQUE, name, email [empty until
    Session 14], answers + config as JSON, created/updated, last_email_opened_at), user_locations
    (one row per person+place, so "who wants Singapore?" is a JOIN), leads_sent (user_id -> users
    ON DELETE CASCADE, sent_on, kind signal|role, company, trigger, url, fit_score; indexed by
    user+date). Functions: get/create/update/list/delete user, record_leads, recently_sent
    (30-day no-repeat), purge_old_leads (12-month retention), mark_email_opened. Each call runs
    as one transaction; foreign keys switched on.
  - app.py — storage functions now call db.py; a duplicate name is caught by the DB's UNIQUE rule
    even under a race. NEW route POST /p/<slug>/delete + "Delete profile" button (confirm box).
  - migrate.py — copies profiles/*.json into the DB (re-runnable; skips existing; JSON files kept
    as a backup).
  - test_app.py — 45 tests (31 old + 14 DB: tables, columns, the Singapore JOIN, UNIQUE, no-repeat
    window, retention purge, open tracking, delete via POST only, CASCADE).
Tim's privacy decisions (12 Nov): add the email column now; TRACK OPENS but disclose it openly;
keep lead history 12 MONTHS; deleting an account deletes EVERYTHING at once.
Concepts (glossary.md): database, SQLite vs Postgres, table/row/column, schema, primary + foreign
key, constraints, CASCADE, SQL verbs, JOIN, normalisation, transaction, index, parameterised
queries / SQL injection, data migration, retention, open tracking.
Still to do in Session 15: wire record_leads/recently_sent into the weekly job; build the tracking
pixel; write the privacy note (disclose open tracking, 12-month retention, delete-everything).

To run: cd ~/Documents/"Claude project"/signals-app  then  python3 migrate.py  (once), python3 app.py
Explore: sqlite3 signals.db   (then SQL; .quit to leave)
Tests:   python3 test_app.py

### ✅ Session 14 — User accounts (DONE 12 Nov)
Decided (Tim, 12 Nov): email MAGIC LINK + SIGN IN WITH LINKEDIN. Covers everyone; no passwords stored.
  - auth.py — the sign-in machinery. Magic link: 256-bit random token, only its SHA-256 HASH stored
    (login_tokens table), 15-minute expiry, single-use (atomic UPDATE), max 3 links per address per
    15 min. Email via the same Gmail app password as the Morning Brief (prints to the terminal if no
    Gmail settings, or EMAIL_MODE=print). Links built from APP_BASE_URL (never the request's Host
    header). LinkedIn = OpenID Connect: authorize -> code -> server swaps code + client secret for a
    token -> /v2/userinfo -> sign in ONLY if email_verified is true. Secrets: env vars first, then
    signals-app/secrets.env (gitignored), then the parent secrets.env (Gmail).
  - app.py — signed SESSION COOKIE (secret key in gitignored .secret_key; HttpOnly, SameSite=Lax,
    Secure once on HTTPS, 30 days). login_required (authentication) + own_profile (authorisation:
    someone else's profile = 404). CSRF token on every POST form. New routes: /login, /login/sent,
    /auth/magic/<token> (GET shows a Sign-in button because email scanners pre-open links; POST signs
    in), /auth/linkedin + callback (state check), /me, POST /logout. One person = one radar; same
    name for two people -> alex-chen-2. Home page no longer lists anyone's profiles. Delete = account
    deleted + signed out (sign-in links go too).
  - db.py — login_tokens table + functions; get_user_by_email, set_email; create_user takes email.
  - claim.py — attaches an email to a pre-accounts profile (Tim's own).
  - templates: login, login_sent, magic_confirm; account bar in base.html; CSRF fields in forms.
  - test_app.py — 86 tests (45 old, adapted + 41 new: sign-in, hashing, single-use, expiry, rate
    limit, no user enumeration, Host-header trick, cookie flags, CSRF, other people's profiles = 404,
    logout, LinkedIn state/verified-email/same-account, delete removes tokens).
Concepts (glossary.md): authentication vs authorisation, IDOR, sessions, cookies, secret key,
passwordless, hash, tokens, link scanners, user enumeration, rate limiting, CSRF, Host header
injection, session fixation, 404 vs 403, OAuth 2.0, OIDC, client ID/secret, redirect URI, state,
email_verified, identity provider / SSO, build-vs-buy auth.

TIM'S HANDS-ON (Session 14):
  1. Run the tests:      cd ~/Documents/"Claude project"/signals-app   then   python3 test_app.py
  2. Claim your profile: python3 claim.py tim-brown-global-and-apac-partnerships <your email>
  3. Sign in by email:   python3 app.py -> localhost:5050 -> Sign in -> email arrives (real Gmail) ->
     click -> Sign in button. Watch the terminal log: POST /login 302, GET /auth/magic 200, POST 302.
  4. Try to break it: click the same link twice; open a private window and visit your /p/... URL.
  5. LinkedIn: create an app at developer.linkedin.com (needs a LinkedIn Company Page to attach it to;
     can be a simple "Opportunity Radar" page), add the product "Sign In with LinkedIn using OpenID
     Connect", add redirect URL http://localhost:5050/auth/linkedin/callback, then put
     LINKEDIN_CLIENT_ID=... and LINKEDIN_CLIENT_SECRET=... in signals-app/secrets.env (TextEdit,
     plain text). Restart app.py -> the LinkedIn button appears.
  6. Commit: git add -A  then  git commit -m "Session 14: accounts (magic link + LinkedIn)"
DONE 12 Nov: Tim claimed his profile, signed in by email link (real Gmail), tested reuse (400),
private window (redirect to sign-in) and sign-out; committed. LinkedIn: Company Page "Opportunity
Radar" (linkedin.com/company/opportunity-radar-source; the plain URL was taken by another page,
so check the name before marketing it), developer app "Opportunity Radar" with the OIDC product,
redirect URL http://localhost:5050/auth/linkedin/callback, client ID + secret in
signals-app/secrets.env (gitignored). Signed in with LinkedIn: consent screen showed the logo +
name/photo/email. Logo: signals-app/static/radar-logo.png.
Still to do in Session 15 (deploy): HTTPS + APP_BASE_URL set to the real address (Secure cookies
switch on automatically), add the production redirect URL in LinkedIn, a privacy note.

### ▶️ NEXT: Session 15 — Deploy for others (full plan agreed 13 Nov)
Goal: 5 testers can sign in at a real https:// address, set up a radar, get a reviewed first briefing
straight away, then a Monday email each week. Two sittings, ~1.5-2h each.

KEY ARCHITECTURE DECISION (start of 15a): move SQLite -> hosted POSTGRES. On a hosting service the
web app and the weekly job run as separate machines; a SQLite file can live on only one of them.
A managed Postgres both can reach is the standard answer. db.py's SQL mostly carries over.

15a — GET IT ONLINE
  1. Decide: host (Render vs Railway — check current prices; avoid sleeping free tiers) + Postgres.
  2. Production-ready code: gunicorn (real web server), debug OFF, Postgres in db.py, settings from
     env vars, /healthz page. Tests updated and passing.
  3. Private GitHub repo for signals-app; push.
  4. Host: web service + Postgres; secrets in the host's settings (SIGNALS_SECRET_KEY, LinkedIn,
     Gmail, APP_BASE_URL). Deploy-on-push (CI/CD, like Session 4).
  5. Live https URL -> APP_BASE_URL; add live callback URL in LinkedIn (keep localhost one too).
  6. Privacy page: what we store, open tracking disclosed, 12-month retention, delete-everything,
     contact. Linked from footer + sign-in page; also LinkedIn app's privacy policy URL.
  7. Sample briefing on the landing page: 3 REAL leads Tim picks from a Radar run, labelled with
     the week, personal bits stripped.
  7a. NAME + DOMAIN (decided 13 Nov): no domain purchase for now — use the host's free address.
     Keep "Opportunity Radar". Revisit only if the trial shows real traction. Name research done:
     Vantage, Foresight, Exec/Executive Edge clash with exec-recruiting firms; "Signal Radar" was the
     cleanest, but signalradar.com is a A$14.6k premium and .io/.app/.dev are taken (check what's on
     them first). Cheaper later options: signalradar.ai/.co, getsignalradar.com, .com.au (needs ABN).
     Keep spend minimal throughout: this is a learning build first.
  7b. INVITE-ONLY (Tim, 13 Nov): an allowlist of invited emails (ALLOWED_EMAILS on the host). Anyone
     else who finds the URL can't create an account or trigger a ~US$2 briefing. Tim adds testers
     to the list only when 15b is done and checked.
  8. Smoke test: Tim signs in on his phone (email + LinkedIn); a second person signs in; check
     they can't see each other.
  CHECKPOINT: app live and shareable; no emails flowing yet.
  PROGRESS 13 Nov: HOSTING DECIDED — Render Starter web service (US$7, Singapore, always on) + Neon
  Free Postgres (Singapore; permanent free tier, no overage billing, scales to zero) + weekly job
  as a Render cron (~US$1) or GitHub Actions in 15b => ~US$8/month. Rejected: Render free (sleeps
  15 min, ~1 min wake; free DB expires in 30 days); Render-only (~US$14); Railway (~US$5-7 but
  metered). CODE DONE (step 2): db.py runs on Postgres when DATABASE_URL is set, SQLite otherwise
  (one set of SQL, translated in _Conn); gunicorn; /healthz (503 if DB down); invite-only
  ALLOWED_EMAILS, fail-closed online (empty list = nobody); site refuses to start online without
  SIGNALS_SECRET_KEY; base URL auto-filled from Render's RENDER_EXTERNAL_URL; copy_to_postgres.py
  moves laptop data to Neon. 100 tests pass (also verified against a real Postgres 16).
  LIVE 13 Nov 12:30 SGT: https://opportunity-radar-9k93.onrender.com (Render Starter, Singapore,
  auto-deploy on commit, health check /healthz). Neon project "Opportunity-radar" (AWS Singapore,
  pooled connection); Tim's profile copied in (copy_to_postgres.py now asks for the string with
  hidden input). Private repo github.com/iamtimbrown/signals-app; Render's GitHub app limited to
  that one repo. Render env vars: DATABASE_URL, SIGNALS_SECRET_KEY, GMAIL_ADDRESS,
  GMAIL_APP_PASSWORD, ALLOWED_EMAILS (Tim only). Neon password reset twice after it appeared in
  chat/screenshots. Tim signed in on his PHONE via the emailed magic link: works end to end.
  Lessons: GitHub's Authorize button stayed disabled in normal Chrome (extension?) -> incognito
  worked; Terminal pastes of secrets are fiddly + leak into screen/history -> use a hidden prompt.
  STEP 5 DONE 13 Nov 16:10: live redirect URL added in LinkedIn (localhost one kept);
  LINKEDIN_CLIENT_ID/SECRET added in Render (Environment -> Edit -> Import from .env ->
  Save, rebuild, and deploy). Tim signed in with LinkedIn on the live site.
  Render tips: the service's own Environment page is under MANAGE (not the "<- Environment"
  project link); signing in to Render again via GitHub works in normal Chrome once authorised.
  13 Nov 16:50: SIGNALS_SECRET_KEY ROTATED in Render (old one showed in a Terminal screenshot).
  Habit: type `clear` before any Terminal screenshot. Radar "already in play" list emptied (Tim:
  no replies from any of them) in opportunity-radar/profile.json; test_radar.py made independent
  of it (32/32). Tim to clear the same box on his live-site profile (My radar -> Edit).
  SAMPLE BRIEFING DECIDED (step 7): a stylised EMAIL mock-up on the landing page, built as the real
  15b email template (one design, used twice). 9 real leads from runs 1+2 (6 + 9 Nov), labelled as
  a real week, made generic (no Tim-specific angles/in-play tags). Signals: Profound (SG APAC HQ),
  Future Secure AI (funding), Gigamon (new ANZ CM), ByteBridge (entering AU), eCloudvalley (AWS SCA),
  Slalom (SG hub). Roles: Megaport Channel Director Asia, VAST Data Alliances Director NVIDIA APJ,
  Airwallex Dir Strategic Partnerships APAC (original postings only). Show topics/sections, fit
  badges, who-to-approach, angle, source links, open-tracking footer. In 15b: dry-run a persona
  from a FORM-built profile and swap in its output if stronger (doubles as an eval).
  PRESENTATION (Tim liked, 13 Nov): place it right after the hero ("what lands in your inbox every
  Monday"). (1) real-email frame: From, subject "6 early signals, 3 roles for this week", Mon 6:47am,
  unread dot, soft shadow/slight tilt; (2) margin call-outs with arrows: why now / who to call /
  your angle / checked source / no repeats for 30 days; (3) top 2-3 leads in full, rest faded with
  "...and 6 more this week"; (4) colour-coded signal-type pills matching "What it watches for" +
  fit badges; (5) phone frame on mobile. Clean white body in a system font, distinct from the navy
  site. Caption: "Real leads from the week of 3-9 Nov 2026. Details trimmed for the sample."
  Draft first at the start of next session for Tim to react to.
  15a SITE TEST (widened, agreed 13 Nov) with a trusted 2nd person (add their email to
  ALLOWED_EMAILS in Render first): sample email renders on laptop + phone; privacy link works;
  uninvited address gets no email; sign-in by email link + LinkedIn; form -> save -> edit ->
  under-the-hood; neither can open the other's radar (paste the URL); delete removes everything.
  The weekly EMAIL itself is tested in 15b (Tim as user #1 for one Monday, then sign-up briefing
  approved by Tim, then testers). 2nd person: Tim's sister (add her email to ALLOWED_EMAILS first).
  CONTACT/SENDER EMAIL (decided 13 Nov): a new dedicated free Gmail for the app (e.g.
  opportunityradar.app@...), used as the privacy-page contact AND the sign-in email sender
  (2-step verification -> app password -> swap GMAIL_ADDRESS + GMAIL_APP_PASSWORD in Render).
  Morning Brief + Radar keep Tim's own Gmail. Do this first next session (~10 min).
  NEXT: steps 6-8 (privacy page, sample briefing email, second-person smoke test). (Neon, copy data, private repo + push, Render,
  LinkedIn callback). Then steps 6-8 (privacy page, sample briefing, smoke test).

16 Nov (15a cont.): prices re-checked — unchanged (Render Starter US$7, Neon Free US$0, cron ~US$1
  => ~US$8/month). Home button now 3-state: signed out -> "Get your radar started" (+ "Already set up?
  Sign in"); signed in, no radar -> "Get your radar started" -> form; has a radar -> "Go to your radar".
  3 new tests (103 pass). Committed + pushed (e3af183) -> Render auto-deploys.
  STILL TO DO in 15a: app's own Gmail, privacy page, sample briefing email, smoke test with sister.
  16 Nov eve: app Gmail CREATED = getopportunityradar@gmail.com (password saved in Chrome Password
  Manager under google.com; passkey on the Mac). 2-Step Verification NOT on yet: Google's new-account
  "security delay" on the phone number blocks it. PARKED. Next time: check 2SV page -> Turn on (phone
  should work once the delay clears; NO authenticator app needed — and beware paid lookalike
  "authenticator" apps; the real Google one is free) -> myaccount.google.com/apppasswords ("Render")
  -> Render: Manage -> Environment -> swap GMAIL_ADDRESS + GMAIL_APP_PASSWORD -> Save, rebuild, deploy
  -> test a sign-in email. Until then sign-in emails keep coming from Tim's own Gmail (fine).
  17 Nov: DONE. Delay had cleared; 2SV on (phone), app password "Render" made, Render GMAIL_ADDRESS +
  GMAIL_APP_PASSWORD swapped, deploy green. Test sign-in email arrived FROM getopportunityradar@gmail.com
  but in SPAM (new sender, no reputation) -> marked Not spam. "Check your email" page now names the
  sender + says check spam / mark Not spam. PRIVACY PAGE built: /privacy (public), linked in footer +
  sign-in page; contact = PRIVACY_CONTACT env (default getopportunityradar@gmail.com). 112 tests pass.
  Deliverability lesson: a brand-new Gmail sender lands in spam; real fix at scale = own domain +
  SPF/DKIM via a transactional sender (Resend/Postmark). For the trial: tell testers to check spam.
  Privacy intro reworded by Tim (17 Nov): "moves that come before a growth push, key partnerships and
  senior hires" — pushed + live. IDEA: align the landing-page copy with that framing.
  17 Nov pm: SAMPLE BRIEFING DONE + live. sample_briefing.py (data) + templates/_briefing.html (email-app
  window around a classic newsletter: navy banner, white card, Arial; the inner .nl part becomes the real
  15b email). Leads re-checked 17 Nov from runs 6/9/16 Nov: full = Profound (APAC HQ, 15+ hires, CEO James
  Cadwallader), Future Secure AI (US$80M at US$1.2B; Capital Brief paywalled -> Startup Daily link),
  Acronis (Tony Stratton GM ANZ); faded = Slalom, Daylight Security, Gigamon + roles vCluster, Block,
  VAST. Dropped: eCloudvalley (30 Oct, outside window), Airwallex/DDN (Tim's own). Caption: "Real leads
  from Radar runs in November 2026." Opens in a <dialog> (also /sample, no-JS fallback) from a hero
  "FROM A REAL BRIEFING" pill beside the main button: rolls in from the right, headline rotates every
  3.6s (pauses on hover, still for reduced-motion) + a link under "What you get". 119 tests.
  Design lessons (Tim): don't push core value props down the page; one entry point not two; a sample
  must look like an EMAIL, not the site; label it so it can't be mistaken for "your radar".
  DECIDED 17 Nov: sister's invite HELD until 15b works (first impressions once; she should sign up and get a
  real briefing). Her email IS already in ALLOWED_EMAILS. Invite email drafted (2 parts: try it now + weekly
  briefing feedback; she KEEPS her profile). 15a smoke test instead = Tim with TWO accounts (his own in a
  normal window + getopportunityradar@gmail.com in a private window; add it to ALLOWED_EMAILS first):
  sign in both, form/save/edit, sample + privacy on phone, each gets 404 on the other's /p/ URL, delete
  the test account -> signed out + blank form on re-sign-in.
  17 Nov 16:05: TWO-ACCOUNT SMOKE TEST PASSED on the live site. getopportunityradar@gmail.com added to
  ALLOWED_EMAILS (kept as Tim's test account). Signed in, form save + edit OK; each account got 404 on the
  other's /p/ URL (Tim's = /p/tim-brown-global-and-apac-partnerships); deleting the test profile signed it
  out and re-sign-in showed a blank form. ==> 15a DONE (checkpoint: live, shareable, private, no emails yet).
  Small fix for later: "Saved ..." timestamps show UTC, not Singapore time.
  Optional (any time): align landing copy with the privacy-page
  "growth push, key partnerships, senior hires" framing).

15b SITTING 1 (18 Nov) — ENGINE CONNECTED + EMAIL BUILT (dry runs only, nothing sent, not deployed)
  signals-app/radar_engine.py = copy of opportunity-radar/radar.py, made multi-user: reset_run() between
  people, per-person COST CAP (BUDGET_USD, default US$4), prompts written TO the reader ("Your ...", no
  he/she), raw AI replies kept for diagnosis, + FIND THE PERSON (Haiku, max 5 lookups, name accepted ONLY
  with a source URL, else title stays). weekly.py = the Monday job: users with email -> config REBUILT from
  form answers each run (app.build_config) -> engine -> to_briefing() -> templates/email/briefing.html
  (inline-styled version of the approved sample design) -> send -> record_leads; per-user try/except
  (fault isolation), purge_old_leads, run summary to ADMIN_EMAIL, exit 1 if anyone failed. --dry-run writes
  previews/<slug>.html + <slug>-ai-replies.md (gitignored). --only=<email|slug>, --budget=.
  db.py: lead_history(), users_for_weekly_job(). test_weekly.py 31 tests; test_app.py 121.
  QUALITY DEBUGGING (the big lesson): form-built hunts returned ~nothing. Cause 1: hunt briefs pasted the
  full sector/industry text (~400 words) -> fixed: short hunt_sectors()/hunt_where() for searches, full
  detail kept for judging fit. Cause 2 (found by reading the AI's own replies via compare.py): every hunt
  RAN OUT OF SEARCHES and rejected good finds 8-14 days old (Profound, Gigamon) -> LOOKBACK_DAYS 7->14 (safe:
  30-day no-repeat memory) and SEARCHES_PER_HUNT 5->7. Result: every hunt now returns something (7 found,
  3 kept, all with named contacts), cost ~US$2.46/person/run. Still: run-to-run VARIANCE in thin weeks
  (Nava found in 1 of 4 runs).
  DONE 18 Nov: Tim's old Radar history (20 leads from radar_state.json, 6-16 Nov) imported into BOTH the
  laptop DB and LIVE Neon via import_history.py (--local / hidden Neon prompt; re-runnable). Imported leads
  count for no-repeats but never appear as "last week" reminders (no details). Neon also got the new
  leads_sent.details column (auto-migration on connect).
  DONE 18 Nov: OPEN TRACKING. GET /o/<token>.gif returns a 1x1 GIF (no-store) and records the open;
  token = itsdangerous-signed [slug, sent_on] with SIGNALS_SECRET_KEY (unforgeable; fake tokens still get
  the image, record nothing). New table email_opens (user, sent_on, first_opened_at; CASCADE on delete;
  purged with leads after 12 months); users.last_email_opened_at kept too. weekly.py puts the pixel in each
  email and the footer then says "This email notes when it's opened (privacy)". NOTE for the Render cron:
  it needs the SAME SIGNALS_SECRET_KEY as the web service or pixel tokens won't verify. Caveat (boardroom):
  opens are approximate — image blocking undercounts, Apple Mail Privacy Protection pre-loads (overcounts).
  Tests: site 128, weekly 43.
  DONE 19 Nov: MONDAY JOB LIVE. Render Cron Job "opportunity-radar-weekly" (Singapore, Starter, same repo,
  build pip install -r requirements.txt, command python weekly.py, schedule 47 22 * * 0 = Mon 06:47 SGT).
  Env: DATABASE_URL, SIGNALS_SECRET_KEY (same as web), GMAIL_ADDRESS/APP_PASSWORD (app Gmail),
  ANTHROPIC_API_KEY, APP_BASE_URL, ADMIN_EMAIL, WEEKLY_ONLY=iamtimbrown@gmail.com (safety valve).
  weekly.py: preflight() refuses to run with missing settings (exit 2). First real Trigger Run 19 Nov 13:04:
  US$2.38, 1 signal (Neo4j: Ish Thukral VP & GM APAC) + 2 roles (Greenhouse originals); briefing + run
  summary both landed in Tim's INBOX; layout/links/footer OK. Old Radar (GitHub, Mon 07:17) kept running
  for side-by-side comparison for 1-2 weeks, then switch off (-US$9/month).
  COST TALLY (estimate, 19 Nov): setup ~US$45-55 one-off; running with 5 users ~US$62/month (Render 8 +
  AI ~54, i.e. ~US$12/user/month, 85% AI). Tim to set an Anthropic monthly spend limit (auto-reload is on).
  DONE 20 Nov: PERSONA EVALS (personas.py: Priya Sydney cyber sales, Marcus SG channel, Mei HK/SG fintech;
  real engine, no DB/email, 8 automatic checks vs landing-page promises). All 3 passed 8/8, ~US$2 each.
  Roles excellent for all; signals thinner for non-Tim profiles. Found + fixed: duplicate company with a
  bracketed name (company_key()). Tim's hypothesis "+AI sector -> more signals" TESTED on Priya/Marcus:
  NOT supported in one run (Priya 1->1, Marcus 5->2; roles arguably better). Lesson: one run per variant
  can't separate effect from variance. Shipped instead: form hint "More signal types means more leads"
  (form already pre-ticks all 5). Later idea: an "AI lens" in hunt wording (e.g. AI security for cyber),
  tested over several runs. Persona spend ~US$10.
  DONE 20 Nov: FIRST BRIEFING ON SIGN-UP. Saving a radar the first time -> users.welcome_status='pending'
  + "New radar: <name>" email to ADMIN_EMAIL. welcome.py (run hourly) builds a 30-DAY look-back briefing
  (engine.set_window), stores it (users.welcome_data), emails Tim a preview + signed approval link.
  /admin/welcome/<token>: admin-only (signed token AND signed in as ADMIN_EMAIL, else 404), iframe preview,
  Approve (POST+CSRF) -> send with pixel + record leads -> 'sent'; Skip -> 'skipped'; failures -> 'error'
  (never retried hourly). jobs.py = ONE hourly cron entry point: welcomes every hour; weekly.py only on
  Monday 06:xx SGT, once (job_runs table); --weekly forces. Render cron changed to schedule 47 * * * *,
  command python jobs.py; website needs ADMIN_EMAIL. Tests: weekly 62, site 137.
  20 Nov 13:19 LIVE TEST PASSED end to end with the test account: sign-up -> "New radar: Test" email ->
  Trigger Run -> "Approve first briefing for Test?" (7 signals, 0 roles [roles box unticked], US$2.77;
  30-day window surfaced Profound/Quantifind/fileAI with named contacts) -> Approve -> first briefing
  arrived in the test Gmail. Fix after test: banner says "Your first briefing" (was "Your Monday briefing").
  ==> 15b DONE. To invite the sister: add her email to WEEKLY_ONLY on the cron (she's already in
  ALLOWED_EMAILS), send the invite email (updated: first briefing within hours, then Mondays).
  Then: compare old vs new Monday emails for 1-2 weeks -> switch off old Radar (opportunity-radar repo
  workflow). Session 16 next = pricing / unit economics (~US$12/user/month, 85% AI).
  TERMINOLOGY (Tim, 20 Nov): Opportunity Radar = an AGENTIC WORKFLOW — code fixes the order of steps and
  calls Claude AGENTS for the research steps (hunts with web search; sub-editor; find-the-person). Not a
  multi-agent system. Only layer 4 (the AI engine) is AI at run time; everything else is ordinary code.
  Boardroom line: "an AI research pipeline wrapped in a small SaaS product".
  SESSION 17 IDEA (Tim interested): a HYBRID — keep the workflow, add ONE agentic "senior researcher"
  step per person that reviews the week's finds and may make a few extra searches to fill thin weeks,
  merge related leads (signal + open role) and drop weak ones; fenced in by budget/step limits; judged by
  multi-run evals. Lesson: when to give AI control, and how to fence it in.
  Invite email to sister: FINAL (option-1 opening "a small AI product to understand first-hand how these
  things get made", home-page reaction step, checklist incl. privacy + all link types + phone).
  20 Nov 15:00: SISTER INVITED — added to WEEKLY_ONLY on the cron (with Tim) and invite email sent. Waiting
  for her sign-up -> "New radar" email -> approve her first briefing. Two lists, set by hand in Render:
  ALLOWED_EMAILS (website: who can sign in) and WEEKLY_ONLY (cron: temporary safety valve for Mondays).
  To open the trial to everyone later: delete the Test radar (test account), then delete WEEKLY_ONLY.
  NEXT: (e) first briefing on
  sign-up (30-day look-back, Tim approves); (g) Tim as user #1 for one Monday; then invite sister (email drafted).
  IDEA (Tim liked): when a company is both a signal AND has an open role, merge into one lead.
  DECIDED (Tim, 18 Nov): "STILL WORTH A LOOK FROM LAST WEEK" section at the bottom of each email: top 3
  SIGNALS from last week (not roles), one line each (company, what happened, who, link), faded, carried
  over ONCE (2 weeks total), no AI cost. Needs: store full lead details in leads_sent (new JSON column);
  reword "no repeats" promise -> "won't come back as NEW leads for 30 days" (email footer + landing page).
  Later: per-lead "done / not interested" link (also measures what people act on).
  DONE 18 Nov: carry-over built (db.last_week_signals, leads_sent.details column + auto-migration, email
  section, reworded promises on email/sample/landing page; "Who:" shown only for real names). 41 weekly tests.
  CANDIDATE POOL DROPPED: the 14-day window already gives each story two Monday runs to be found, and the
  no-repeat memory stops doubles — a pool would add complexity for little gain.

15b — THE WEEKLY ENGINE FOR EVERY USER
  1. Engine adapter: radar.py runs from a user's config in the DB (not profile.json).
  2. Weekly job (host cron, Mondays 06:47 SGT): loop all users; one user failing doesn't stop
     the rest; per-user cost cap; run summary emailed to Tim.
  3. No-repeats: recently_sent() filters, record_leads() saves what was sent; purge_old_leads()
     monthly.
  4. Per-user email (ranked by fit, who-to-approach + angle, source links, in-play flag). Gmail
     SMTP is fine for 5 (limit ~500/day); note: a transactional email service (Resend/Postmark +
     SPF/DKIM) is the scale-up path.
  5. Open tracking pixel + disclosure line in each email.
  6. FIRST BRIEFING ON SIGN-UP: 30-day look-back; goes to Tim for approval first; "quiet week" honesty
     if few strong leads.
  7. Evals before inviting: dry-run 3-4 personas (e.g. Sydney sales leader, Singapore channel head,
     fintech partnerships director, Tim) and score against the landing-page promises.
  8. Go live with Tim as user #1 for one Monday, then invite testers.
  DONE = every landing-page promise checked off.

AI COST DECISION (Tim, 13 Nov): run the trial WEEKLY and do it well (~US$45/month for 5 users;
~US$80 first month incl. sign-up briefings + persona dry-runs). Build the cheap-model split (Haiku
filters, Sonnet writes) into 15b from the start. Other levers (shared searches across users,
fortnightly, fewer hunts) assessed only if it becomes ongoing — shared searches = Session 16 lesson.
Costs: hosting + Postgres ~US$10-25/month (confirm at 15a); AI ~US$2 per user per run -> ~US$40/month
for 5 testers + ~US$2 per sign-up briefing. Feeds Session 16 (pricing / unit economics).
Concepts: PaaS, production web server (WSGI/gunicorn), environment config, managed database /
Postgres, stateless app servers, health checks, CI/CD, background jobs / cron workers, multi-tenancy,
fault isolation, per-tenant cost caps, email deliverability (SPF/DKIM), privacy notice.

### ▶️ NEXT STEPS (agreed 4 Dec)
Fixes done 1-4 Dec: Neon free compute ran out (100 CU-h) because /healthz pinged the DB every few
seconds -> /healthz no longer touches the DB (/healthz/db does, for humans). Radar, Morning Brief and
AI tracker dates now Singapore time (were UTC). Check Neon usage ~8 Dec (<15 CU-h = fine).
Git habit: in "Claude project" and ai-tracker, always `git pull --rebase --autostash` before `git push`
(their scheduled jobs save to GitHub). signals-app doesn't need it.

Order agreed:
  A. PROMPTING SESSION (next, while waiting for sister feedback)
     - Read the Radar's real prompts in radar_engine.py (research, sub-editor, find-the-person)
     - Tim rewrites one (e.g. the angle, or "who to contact")
     - Test old vs new over several runs with the persona checks: a prompt is only better if
       repeated runs show it (lesson from the +AI persona test)
     - Prompting Claude-the-builder: define "good", ask for options before code, push back early
  B. AGENT WORK (Tim keen to see how deep the value goes) - pick one:
     Radar extensions:
       - WARM-PATH agent: match each lead against Tim's LinkedIn connections export -> who he knows
         there / best way in (likely highest value: signal -> someone to message today)
       - OUTREACH drafter: first message per lead in Tim's voice (pairs with warm-path)
       - LEAD WATCHER: keeps tracking companies Tim flags; reports new moves
       - ASK YOUR RADAR: chat across all past leads (RAG)
       - SENIOR RESEARCHER hybrid (the Session 17 idea above)
     Separate projects:
       - MEETING-PREP agent: company + person -> one-page brief, likely questions, Tim's angle
         (quick build, immediate use for interviews/BD meetings, teaches the core agent loop)
       - Multi-agent DEAL ROOM: researcher + sceptic + strategist produce an account plan
         (most advanced pattern; strong boardroom story)
  C. Session 16 pricing/payments once trial feedback is in (agent features change cost per user)
  D. Session 18: five real users. Housekeeping: compare old/new Monday emails -> switch off old
     Radar; delete Test radar; remove WEEKLY_ONLY; Anthropic spend limit (~US$75/month).

### ▶️ The Product Track: "full AI stack in practice" (Sessions 12+)
Shift of goal: Sessions 1-11 built agents that serve ME. The product track builds a small real
SaaS product that OTHER people log into and pay for — the layer around the AI that real products
need. Practice product: an "early signals" intelligence app (who's raising, entering a market or
appointing a regional head), reusing the Radar engine so the new learning is everything around it.
Each session still ends with something working + the boardroom layer.

  12. A real web app — pages + a form to describe what you're looking for (replaces hand-editing
      a JSON config). Concepts: frontend vs backend, routes, HTTP, web frameworks.
  13. A database — store each user's profile and results. Concepts: tables, SQL, schema.
  14. User accounts — sign-up/login, passwords done properly, "Sign in with Google".
      Concepts: authentication vs authorisation, sessions, OAuth, security basics.
  15. Deploy for others — hosted app, real URL, a weekly job per user. Concepts: PaaS hosting,
      background workers, multi-tenancy.
  16. Payments — Stripe subscriptions in test mode. Concepts: billing, webhooks, unit economics
      (AI COGS ~$2/user/week -> what must it cost?).
  17. Run it reliably — monitoring, alerts, per-user cost caps, privacy. Concepts: observability,
      SLAs, data protection (Australian Privacy Act).
  18. Five real users — feedback, usage, pricing test. Concepts: product-market fit, retention.
Roughly 8-12 sessions. Optional side quest first: a short Radar tuning pass (see private notes).

### ✅ Session 12 — A real web app (DONE 11 Nov)
Built signals-app/ — "Early Signals", a Flask web app (gitignored here; own private repo in
Session 15). Pages + a form to describe what you're looking for; saving it writes the SAME config
shape radar.py reads, so the engine is unchanged. Routes: GET / (profiles), GET+POST /new (form),
GET /p/<slug> (view + "under the hood" config), GET+POST /p/<slug>/edit, GET /p/<slug>.json (API).
  - app.py — the BACKEND: form choices as config (locations -> match keywords, seniority levels,
    5 signal-hunt templates filled with each user's places + sectors), validate(), build_config(),
    storage = one JSON file per profile in profiles/ (crude on purpose — Session 13 = database).
  - templates/ (base, index, form, view, 404) + static/style.css — the FRONTEND (Jinja templates).
  - test_app.py — 26 tests with Flask's test client: pages, validation (400 + answers kept),
    POST -> redirect -> GET, edit, the JSON API, security (path tricks, HTML escaping), and
    ENGINE COMPATIBILITY: radar.py's own prompt + filters run on the form's output.
Key concepts: frontend vs backend, HTTP (request/response, GET vs POST, status codes 200/302/
400/404), routes, web framework (Flask), templates, form validation ("never trust the browser"),
POST-redirect-GET, API = same data without the HTML, debug mode. All in glossary.md.

To run: cd ~/Documents/"Claude project"/signals-app
        pip3 install flask        (once)
        python3 app.py            then open http://localhost:5050   (Ctrl+C to stop)
Tests:  python3 test_app.py
Port 5050, not 5000: macOS AirPlay Receiver squats on 5000.
Done 11 Nov: Tim ran it, saved his own profile, watched the HTTP log (200/302/304/400/404), tried
the <script> test, ran the tests, made signals-app/'s first commit. Role types updated to drop
"alliances"/GSI and add AI-stack partnerships. Lesson: the public repo gets daily robot commits
(Morning Brief), so `git pull --rebase` before `git push`.
NEXT (before Session 13): Tim reviews the form critically, as if he were one of the 5 test users.
  Start it: cd ~/Documents/"Claude project"/signals-app  then  python3 app.py  -> localhost:5050
  Ask: is each question clear to a stranger? anything missing? anything unnecessary? do the options
  fit? does "What the engine will hunt for" describe what you'd actually want found? Also: which of
  the 4 possible customer groups is it for (job seekers, recruiters, vendor sales/partnership people,
  investors)? — that choice shapes the questions. Bring notes; Claude makes the changes.
  How Tim wants sessions run: start each with WHAT we're building, WHY, and WHAT TO WATCH FOR.
FORM REVIEW DONE (12 Nov) — Tim reviewed it as a tester would. Changes: "New radar profile"; "Your
  background" with paste-your-LinkedIn/CV hint, 100-300 word guide, live word counter (first frontend JS),
  400-word cap enforced in the backend; locations widened to all APAC, grouped by sub-region with
  "All of ..." buttons; role types expanded + grouped (channel, strategic accounts/CS, solutions/pre-sales,
  strategy/corp dev) with old names mapped so saved profiles still open; sectors split into TWO questions
  (what the company sells / which industries it serves + "anything more specific"); "Pivotal partnerships
  that create new opportunities" (display labels now separate from engine hunt names); "Which early
  signals matter to you?"; generic example text. Visual: executive navy/teal theme + original radar mark,
  slow sweep animation, styled content boxes. Tests: 31.
  Signal labels now match the home page (done 12 Nov).
REMINDER for Tim: on your own radar profile (Edit), move "Thailand" to the Bangkok tick box, tick your
  tech-company types + Financial services, then save.
THEN: Session 13 — a database.
LANDING PAGE (12 Nov): app renamed "Opportunity Radar"; home page now carries Tim's value proposition
  (headline "See the opening before it's advertised", What it watches for / What you get / How it works).
  Target customer chosen: senior job seekers. The page describes the FINISHED product — its promises are
  the acceptance checklist before inviting the 5 testers: weekly Monday email per user, ranked by fit;
  who-to-approach + fit angle per lead; strict role filter; source-checked; 30-day no-repeat + in-play
  flag; profile edits flow into the next email (Sessions 13-15 must deliver these).
  FEATURE TO ADD (tuning pass): a TRUSTED-SOURCES list — have the Radar favour named outlets per market
  (e.g. AFR, DealStreetAsia, Business Wire/GlobeNewswire, Seek, MyCareersFuture) via web_search's
  allowed/priority domains, so the landing page can honestly name them. Watch: paywalled outlets
  may only yield snippets; measure hit rate on a dry run before promising any outlet by name.

### Other options (later)
RAG and MCP can slot into the product track later. RAG in practice — best done on business documents, for interview credibility (personal RAG
over CVs judged low value: the CV and pitches already exist). MCP. Refine the investment digest.

### Later / optional
- Richer redesign of the homepage (Claude builds it, Tim ships it)
- VPS session: rent a small server, SSH in, nginx — the manual way
- Custom domain (e.g. timbrown.com, ~$15/yr)

---

## Working notes

- Project folder: ~/Documents/Claude project (note the space — quote it in
  Terminal: `cd ~/Documents/"Claude project"`)
- Folder is in Documents, which may sync to iCloud — consider moving to
  ~/code before the git session gets serious.
- Restart local site anytime:
  `cd ~/Documents/"Claude project"` then `python3 -m http.server 8000`
- TextEdit is set to show HTML as code (Settings → Open and Save).
- Organization system: one chat per session, named clearly; durable stuff
  lives in files here, not in threads; update this file at end of each session.
