<div align="center">
  <div>
    <img width="1000px" src="https://github.com/giovannism20/awesome-supabase/blob/main/Supabase.png" alt="Awesome Supabase">
  </div>
  <br>
  <a href="https://awesome.re">
    <img src="https://awesome.re/badge-flat2.svg" alt="Awesome">
  </a>
  <br>
  <br>
  <p>
    <a href="https://app.supabase.io/">Supabase</a> is an open-source alternative to Firebase
  </p>
</div>

# Awesome Supabase

> A curated list of awesome things related to Supabase.

Supabase is an open source alternative to firebase helping in the process of developing a customizable backend for your application. You can start a project with a database, authentication and other things quickly.

## Contents

- [SDKs](#sdks)
- [Postgrest](#postgrest)
- [Realtime](#realtime)
- [GoTrue](#gotrue)
- [UI Components](#ui-components)
- [Projects Using Supabase](#projects-using-supabase)

## SDKs

- [supabase-js](https://github.com/supabase/supabase-js) - Supabase official SDK for JavaScript/Typescript.
- [supabase-py](https://github.com/supabase/supabase-py) - Supabase official SDK for Python.
- [supabase-dart](https://github.com/supabase/supabase-dart) - Supabase SDK for Dart (Flutter) (community).
- [supabase-csharp](https://github.com/supabase/supabase-csharp) - Supabase SDK for C# (community).

## Postgrest

- [postgrest-kt](https://github.com/supabase/postgrest-kt) - Postgrest library for  Kotlin.
- [postgrest-dart](https://github.com/supabase/postgrest-dart) - Postgrest library for Dart.
- [postgrest-csharp](https://github.com/supabase/postgrest-csharp) - Postgrest library for C#.
- [postgrest-py](https://github.com/supabase/postgrest-py) - Postgrest library for Python.
- [postgrest-rs](https://github.com/supabase/postgrest-rs) - Postgrest library for Rust.
- [postgrest-swift](https://github.com/supabase/postgrest-swift) - Postgrest library for Swift.
- [postgrest-js](https://github.com/supabase/postgrest-js) - Postgrest library for JavaScript.

## Realtime

- [realtime-csharp](https://github.com/supabase/realtime-csharp) - Realtime library for C#.
- [reatime-dart](https://github.com/supabase/realtime-dart) - Realtime library for Dart.
- [realtime-js](https://github.com/supabase/realtime-js) - Realtime library for JavaScript.
- [realtime-py](https://github.com/supabase/realtime-py) - Realtime library for Python.

## GoTrue

- [gotrue-csharp](https://github.com/supabase/gotrue-csharp) - GoTrue for C#.
- [gotrue-js](https://github.com/supabase/gotrue-js) - GoTrue for JavaScript.
- [gotrue-dart](https://github.com/supabase/gotrue-dart) - GoTrue for Dart.
- [gotrue-java](https://github.com/supabase/gotrue-java) - GoTrue for Java.
- [gotrue-kt](https://github.com/supabase/gotrue-kt) - GoTrue for Kotlin.

## UI Components

- [next-server-components](https://github.com/supabase/next-server-components) - Next Server Components.
- [refine](https://refine.dev) - A React-based framework for building data-intensive applications in no time.

## Blogs
- [Introduction to supabase and Auth](https://aalam.in/blog/supabase-auth-intro-setup-next)
- [Fix "new row violates row-level security policy" in Supabase](https://fixrls.dev/new-row-violates-row-level-security-policy) - Troubleshooting guide for INSERT/UPDATE failures caused by missing or failing WITH CHECK policies.
- [Supabase service_role key: safe usage and exposure checklist](https://fixrls.dev/supabase-service-role-key) - Checklist for keeping the service_role key off the client and rotating it after exposure.
- [Supabase anon key exposed: safe or dangerous?](https://fixrls.dev/supabase-anon-key-exposed) - Explains when a public anon key is expected and when missing RLS makes it dangerous.
- [Supabase MCP safe setup for Cursor and Claude Code](https://fixrls.dev/supabase-mcp-safe-setup) - Guardrails for connecting AI coding tools to Supabase without leaking secret keys.
- [Supabase Oct 30 grants change: fix 42501 on new tables](https://fixloop.dev/guides/supabase-oct-30-grants-change) - Why new public tables return permission denied (42501) after Oct 30, 2026 even with RLS on, and the GRANT SQL to fix it.
- [Supabase growth teardown: 111,751 stars and 19.9M weekly downloads, what the numbers actually measure](https://javis.im/analysis/supabase/index-en) - Evidence-cited analysis of Supabase's growth metrics with sources marked as fact, inference or opinion.
- [Security checklist for Lovable, Bolt and Cursor apps](https://project-feldspar.com/guides/ai-built-app-security-checklist.html) - Eight checks to run before real users join an app built with Lovable, Bolt or Cursor on Supabase: RLS, keys, storage, ownership checks and secrets.
- [Supabase "permission denied for table" (error 42501): why new tables break and the fix](https://buildwiththis.com/free/supabase-permission-denied-42501/) - Request-by-request test of the Oct 30, 2026 grants change on a Supabase test project, including recreated tables and new views, with the per-table GRANT, RLS and policy fix.
- [Is Supabase secure? What it covers and what you must](https://madsalt.tech/blog/is-supabase-secure/) - What the platform secures (SOC 2 Type 2, ISO 27001, encryption) and what stays your job: RLS, keys and auth settings.
- [Supabase view bypasses RLS? Fix it with security_invoker](https://getshipready.github.io/guides/supabase-view-bypasses-rls.html) - Postgres views run as their owner by default, so a view can return rows your RLS policies block; one query to find them and the `security_invoker = true` fix.
- [Supabase legacy anon and service_role keys retirement: safe migration](https://getshipready.github.io/guides/supabase-legacy-api-keys-migration.html) - How to tell whether an app still uses the eyJ legacy keys, the swap to publishable/secret keys, and the mistake that puts the secret key in the frontend bundle.
- [Edge function returns 401 "Invalid JWT" after switching to the new API keys](https://getshipready.github.io/guides/supabase-edge-function-invalid-jwt-new-keys.html) - Why edge functions reject sb_publishable/sb_secret keys and the fix that doesn't make the function public.
- [Self-hosted Supabase architecture diagram](https://app.iceshore.ai/en/design/d97716afd581f0a0cc7.69639491/) - Unofficial interactive map of the services in the self-hosted `docker/docker-compose.yml`, with use cases such as subscribing to table changes.
- [Supabase free tier: 500MB database and the 1-week inactivity pause (Chinese)](https://vpslu.com/yangmao/supabase-free-tier.html) - Chinese overview of the Supabase Free plan as documented on 2026-12-24: 500 MB database, 5 GB egress, 1 GB storage, 2 active projects, and the automatic pause of free projects with too little database activity within 7 days (restorable within 1 year).

## Tools and Extensions
- [GuardLayer](https://www.guardlayer.io) - Free static security scanner for Next.js + Supabase apps; flags exposed keys, missing/disabled RLS, over-permissive policies, and unprotected routes on every push, with the exact fix.

- [backupdrill](https://github.com/backupdrill/cli) - Back up the database and Storage files to your own bucket, with scheduled restore-verification drills (MIT CLI).
- [Bible School LMS](https://github.com/ArVaViT/biblie-school) - Free, open-source LMS built on Supabase (Auth, Database with RLS, Storage). Designed for Bible schools and nonprofits.
- [Edge Worker](https://pgflow.dev) - Library that Supercharges Background Tasks and Supabase Queues
- [MailKite SaaS Starter](https://github.com/mailkite/saas-startup) - Open-source Next.js 15 SaaS starter kit with self-contained auth (Google/GitHub OAuth + email/password), Stripe subscriptions, teams, and Postgres on Supabase (Drizzle ORM).
- [supabase-plus](https://github.com/dsplce-co/supabase-plus) - An extra set of tools for managing Supabase projects, going beyond the possibilities of the regular Supabase CLI.
- [Nemesis Shield](https://github.com/eobi/nemesis_shield_sdks) - Wrap a Supabase Edge Function in a positive-security WAF with one line (withShield from jsr:@nemesis-shield/edge); it learns each function's normal requests and blocks the rest. Open-source SDKs (MIT), free tier.
- [Seatbelt Lite](https://github.com/clemcube/seatbelt-lite) - Claude Code plugin that refuses views in `public` without `security_invoker` before the SQL is sent through MCP, so an AI agent can't expose rows to the anon key (MIT).

- [supabase-rls-leak-demo](https://github.com/cekuu35/supabase-rls-leak-demo) - Minimal reproducible Supabase/Postgres RLS isolation failure that runs entirely in PGlite (no cloud project or credentials), plus a free read-only audit SQL that flags RLS-disabled tables, permissive USING(true) policies, and cross-tenant read/write leaks (MIT).
- [1bench](https://1bench.dev/supabase) - Paid desktop client for Supabase Postgres with pgvector support.

- [HTMLRadar](https://htmlradar.com) - Hosted service that turns an HTML file into a tracked share link with per-viewer read analytics, built on Supabase and Cloudflare Workers.
- [RowShield](https://rowshield.dev/) - Checks a deployed Supabase app from the outside for tables and storage that anonymous callers can read, with a free read-only probe; paid plans add scheduled RLS policy and drift checks.
- [Ekwo OS](https://github.com/Ekwo-ai/ekwo-os) - Open-source double-entry accounting core as Postgres migrations: RLS on every table, versioned country packs, import of existing books, a CLI installer and an MCP server (AGPL-3.0; format libraries MIT).
- [supabase-security](https://github.com/Perufitlife/supabase-security-skill) - Lints `supabase/migrations` with no credentials for the Oct 30, 2026 Data API grants change: tables and views with no GRANT, grants to anon on tables with RLS off, blanket `on all tables` grants, SECURITY DEFINER functions callable through PUBLIC. Proposes least-privilege grants that mirror your policies; CLI and GitHub Action (MIT).
- [Supabase RLS self-audit](https://github.com/cryptoscooter99/supabase-rls-audit) - Two read-only SQL queries for the SQL Editor. The RLS audit flags tables with RLS off, `USING (true)` policies, policies not tied to the caller, views without `security_invoker`, API-callable `SECURITY DEFINER` functions and open storage policies, with the fix for each. The grant check covers the Oct 30, 2026 Data API grants change: whether new tables are still auto-granted, tables `service_role` or `authenticated` cannot reach (with the grant to add), and reachable tables with RLS off (MIT).
- [AltoRank](https://github.com/AltoRank/altorank) - Open-source SEO content software built on Next.js + Supabase: readiness checks, keyword research and drafts into a review queue, with a hosted MCP server (AGPL-3.0).
- [looot-tables](https://github.com/loootai/looot-tables) - Open-source Clay alternative for developers: enrichment tables on Supabase Postgres and Next.js (MIT). Import a CSV, add a column that runs a looot data API call (work email, company data, Google results), see the cost before it runs. Needs a looot API key; no demo mode.
- [FixLoop Supabase grants checker](https://fixloop.dev/tools/supabase-grants-checker?src=awesome) - Free browser tool for the Oct 30, 2026 Data API grants change. Paste migrations to find new `public` tables with no GRANT (they return 42501 even with RLS on) and copy least-privilege GRANT statements. SQL stays in the browser, no signup.
- [Next.js Supabase Stripe Security Checker](https://github.com/edtrackai/nextjs-supabase-stripe-security-checker) - Free CLI and GitHub Action that scans Next.js + Supabase + Stripe repos for common mistakes: service-role keys in client code, tables without RLS, write policies with `using (true)` and unsafe Stripe webhooks; 24 checks, runs locally (MIT).
- [RLS Radar](https://rlsradar.vercel.app/) - Free, read-only check of a deployed Supabase app from the outside: detects keys shipped in the frontend bundle, flags exposed `service_role`/secret keys, and lists tables and storage buckets that answer to the anon key (counts only, no rows stored). Requires an ownership confirmation.
- [SupaBaseFolder](https://github.com/zacfink/SupaBaseFolder) - macOS menu bar app that mirrors every table into a folder as live .xlsx/.json files and syncs edits both ways over Realtime, with an offline queue, bulk-delete confirmation and a restore log (MIT).
- [instancez](https://github.com/instancez/instancez) - Backend for Developers and Agents - single-binary, runs anywhere.
- [supabase-email59-send-hook](https://github.com/icedsg/supabase-email59-send-hook) - Send Email Hook as an Edge Function: sends sign-up, magic link, password reset, invite and email change emails through the email59 API, with no SMTP or domain setup; checks the hook signature and has no dependencies (MIT).
- [VibeRaven](https://github.com/ohad6k/VibeRaven) - Open-source CLI that checks AI-built Supabase + Vercel apps for launch gaps before you ship: tables without RLS, `USING (true)` policies, service_role keys in client code, `SECURITY DEFINER` functions the anon key can call. Reads your repo and migrations locally with `npx -y viberaven check`; a repo check, not a live database test. `npx -y viberaven race` reproduces concurrency and data integrity bugs on in-process PostgreSQL and reruns the same case to verify the fix (MIT).
- [FastAPI Supabase Starter](https://starter.budeglobal.in) - Paid SaaS starter for Python: a FastAPI backend that calls Supabase with each caller's token, so RLS covers the web app, API keys and its MCP server. Organizations, roles, Stripe and Razorpay, AI assistant.
- [validra-check](https://github.com/Teo102/validra-check) - Fast, read-only CLI scanner to find exposed Supabase tables, missing RLS policies, and leaked secret keys in web apps.
- [SniffPup](https://sniffpup.com/) - Free passive outside scan of a deployed Supabase web app: flags service_role/secret keys shipped in the frontend and tests whether the public anon key can read your tables, plus public `.env`/`.git` files and missing security headers. Website and GitHub Action ([sniffpup/scan-action](https://github.com/sniffpup/scan-action), MIT).
- [Tuvio](https://tuvio.dev/) - Flags row level security policies that leak data in your Supabase SQL migrations (open to anyone, open to any logged-in user, RLS off, trusting user_metadata, SECURITY DEFINER without search_path), plus keys in git history and the live site. Free scans.
- [RLS Check](https://rls.lifeadminpilot.com/) - Free check for the Supabase RLS mistakes the Security Advisor misses: policies that let signed-out visitors in (`auth.uid() is null or ...`), users who can change their own role, policies that trust `user_metadata`, delete-anyone policies and open storage buckets. Run one read-only query in the SQL Editor and paste the result; the analysis runs in your browser, nothing is uploaded, no signup.
- [Leakproof](https://github.com/beingRealFrank/leakproof) - Free open-source scanner (CLI and GitHub Action) for AI-built apps: flags Supabase tables without RLS, allow-all policies, service-role keys behind public env prefixes and committed .env files. Also a browser-only [RLS policy checker](https://beingrealfrank.github.io/leakproof/supabase-rls-policy-checker.html).
- [SpacePost](https://docs.spacepost.dev/tools/smtp/supabase/) - Resend-compatible transactional email API on Amazon SES (EU company), SMTP relay + MCP server. Step-by-step custom SMTP setup for Supabase Auth emails, tested on a hosted project.
- [SiftingIO Wrapper](https://github.com/SiftingIO/supabase-fdw) - Read-only WebAssembly foreign data wrapper for Supabase/Postgres to query SiftingIO market data with SQL; Apache-2.0 code, SiftingIO API key required.
- [Reeve Supabase backups](https://reeve.page/supabase-backups) - Hosted backups for a Supabase project, taken from outside it and on the free plan too: the database through a read-only key, plus the files your users uploaded to Storage, on a schedule. Copies are encrypted and kept off the project, so deleting the project does not take them with it. Every copy is read back and each table's row count compared against the database before it counts as verified, a restore puts rows and files back behind one button after saving current state first, and the database downloads as a standard dump whenever you want it. Paid, with a free trial. The dump-and-verify half on its own is free as a GitHub Action: [supabase-backup-action](https://github.com/Reeve-page/supabase-backup-action) (MIT).
- [Madsalt Supabase Checker](https://madsalt.tech/tools/supabase-security-check/) - Free read-only check of a Supabase project from the inside: approve read-only OAuth for one project and get 46 checks on RLS, policies, grants, auth settings, storage and Edge Functions, with fix SQL for each finding. Never reads table rows or keys.
- [supabase-rls-check](https://github.com/blitzhash360-web/supabase-rls-check) - Offline CLI and GitHub Action that scans SQL migrations for tables without RLS, `USING (true)` policies and public storage buckets, and frontend code for service-role key leaks (MIT).
- [Supabase Keep-Alive Action](https://github.com/caelum0x/supabase-keep-alive-action) - GitHub Action that keeps a free-plan project from pausing after 7 days idle: pings the REST API and a real table or RPC with the anon key, retries, detects an already-paused project (HTTP 540), and warns before GitHub disables the schedule on a quiet repo (MIT).
- [Splyt MCP server](https://github.com/AwesomeZaidi/splyt-mcp) - Hosted, read-only MCP server for a workout tracker, running as one Supabase Edge Function. Supabase Auth's OAuth 2.1 server (dynamic client registration, PKCE) signs in Claude and ChatGPT, and every query runs with the caller's token, so row-level security decides what each client can read.
- [Supabase RLS checker](https://keybrum.com/tools/supabase-rls-checker) - Run one read-only query in the SQL editor and paste the result: lists tables with row level security off, policies open to everyone, and views and functions that skip RLS, each with the SQL that fixes it.
- [VibeLocked LeakCheck](https://vibelocked.com/leakcheck/) - Free read-only scan of a deployed app from the outside: names each table the public anon key can read, and flags `service_role` or `sb_secret_` keys in the frontend bundle plus public `.env`/`.git` files. No sign-in, no writes; paid Pro rescans after each deploy.
- [Ship-Ready Lite](https://github.com/getshipready/ship-ready-skills) - Free offline quick scan plus 53 agent skills for apps built with Lovable, Bolt or Cursor on Supabase. Run one Python script on the repo: it flags tables without RLS, `using (true)` policies, views that skip RLS, service-role or secret keys in frontend code, unverified Stripe webhooks and API routes that skip the caller check, then prints one prompt to paste back into the AI tool to fix them all. No account, no network calls, nothing uploaded (MIT).
- [ReviveDB](https://revivedb.dev) - Automatic Supabase backups of your whole project: data, user accounts, files and server code. Every database backup is restore-tested. Hosted, with a free plan.
- [VibeShield](https://vibe-checker.appwrite.network) - Free read-only 6-phase external scanner and MIT [GitHub Action](https://github.com/zColdWater/vibeshield-action) (`uses: zColdWater/vibeshield-action@v1`) for Supabase apps: unpacks client JS bundles across 52 secret patterns (`service_role` JWTs and API keys), probes up to 20 public PostgREST tables and RPCs for missing RLS, checks `.env`/source maps, and audits TLS/CSP/HSTS headers ($2 one-time fix patch unlock).

- [supabase-rls-audit-cli](https://github.com/VirilePeak/supabase-rls-audit-cli) - Zero-dependency, read-only Node.js CLI and GitHub Action (`uses: VirilePeak/supabase-rls-audit-cli@v1`) for deployed Supabase apps and local SQL migrations: detects exposed PostgREST tables (column names only, never prints row values), leaked `service_role`/`sb_secret_` and API keys in client JS bundles, tables missing RLS, `USING (true)` policies, and `SECURITY DEFINER` functions without `SET search_path`. Also available as a free no-install browser check at [BreachSweep Supabase RLS Scanner](https://breachsweep.com/supabase-rls-scanner) (MIT).
- [RattleCheck](https://github.com/chaseakub/rattlecheck) - Checks local Supabase migrations for grants that expose private columns on public tables. Run `npx rattlecheck@latest` from the repo root, without database credentials.

- [Billing Watchdog](https://github.com/mariostosic0806/billing-watchdog) - Zero-credential CLI, MIT GitHub Action (`uses: mariostosic0806/billing-watchdog@v2.4.2`), native Claude Code plugin (`/billing-watchdog:audit`), and offline browser linter ([live portal](https://mariostosic0806.github.io/billing-watchdog/)) for Stripe + Supabase billing and RLS migrations: flags `FOR SELECT USING (true)` policies on billing tables, `SECURITY DEFINER` RPCs callable by `PUBLIC`, partial `stripe_event_id` unique indexes that break `ON CONFLICT`, and parallel `streamText` `onFinish` credit races (MIT).
- [LogBrew](https://docs.logbrew.co/guides/supabase) - Error monitoring and log management for Supabase projects. An OpenTelemetry log drain sends Postgres, Auth, Storage, and Edge Functions logs, and the JavaScript SDK captures errors from Edge Function code. Hosted, with a generous free tier.
- [LockBefore](https://app.lockbefore.com/) - Paste a public GitHub URL to see leaked keys, a service-role key in client code, and Supabase RLS issues, with fix prompts. No install, no email.
- [VibePreflight](https://github.com/dvqn-neyugn/vibepreflight) - Zero-dependency local CLI (`npx vibepreflight-cli scan .`), VS Code extension, and 100% client-side [browser scanner](https://vibepreflight-c5i.pages.dev/) for Supabase + Next.js apps: catches tables missing/disabling RLS across multi-file migrations, `USING (true)` policies, `GRANT ALL TO anon`, unpinned `SECURITY DEFINER` functions, `NEXT_PUBLIC_` secret leaks, and wildcard CORS (MIT core).
- [Mailtrap](https://docs.mailtrap.io/integrations/guides/supabase/transactional-emails) - Email API and SMTP for transactional and bulk email. A native integration fills in custom SMTP for Supabase Auth emails (confirmations, magic links, password resets), so you're no longer on Supabase's default email rate limit.
- [TruKit](https://github.com/Robert-Long52/swiftui-supabase-starter-kit) - Paid SwiftUI starter kit for iOS with Supabase Auth, Row Level Security, Edge Functions and a real-time map; the linked repository is the product page.
- [PatchLabs free RLS check](https://patchlabs.dev/tools/rls-check) - Paste a public GitHub repo; it reads `supabase/migrations` as text, with no sign-up and nothing sent to your project, and lists which tables the anon key or any signed-in user can read, plus 13 policy patterns behind most leaks (each linked to a fix). It also reads a payments webhook in `supabase/functions` and flags tables where a user can set their own paid status. Open-source CLI and GitHub Action: [patchlabs-cli](https://github.com/manra399/patchlabs-cli).
- [SupaLens](https://supalens.qthink.ai) - Simulates Supabase RLS policies in your browser to check whether one user can read or change another user's rows.
- [Supabase RLS Semgrep rules](https://github.com/kasparovabi/semgrep-rules/blob/main/rules/sql/supabase-rls.yaml) - Three Semgrep rules for SQL migrations: permissive `USING (true)` or `WITH CHECK (true)` policies that apply to `anon` or `PUBLIC`, and `DISABLE ROW LEVEL SECURITY`. Regex based, with tests and a [short guide](https://github.com/kasparovabi/semgrep-rules#supabase-and-postgres-row-level-security); tables where RLS was never enabled are not caught (MIT).
- [pgfence](https://github.com/flvmnt/pgfence) - CLI and GitHub Action that reads `supabase/migrations` without a database and reports the lock each statement takes, what it blocks, and a safer rewrite (MIT).
- [Caelo](https://github.com/irthlabs/caelo) - Checks SQL migrations for tables without row-level security and flags service role keys in application files.
- [ScanYourSite](https://scanyoursite.app/en/for/supabase) - Free outside-in check of a deployed app that flags a Supabase `service_role` or secret key shipped in its public JavaScript (the anon/publishable key is reported as expected, not as a leak), along with security headers, TLS and other launch basics; no signup. Counting the rows each table returns to the public key is a paid check that runs only after you verify you own the domain, and row contents are never read.
- [MondayMedic Supabase RLS checker](https://mondaymedic.com/tools/supabase-rls-checker) - Free browser check of a pasted Supabase migration, schema dump, or `select * from pg_policies` output. Flags `public` tables with row level security off, `using (true)` or `with check (true)` policies, `disable row level security`, views without `security_invoker`, policies that read their own table, and public storage buckets or a `service_role` key in the paste. The SQL stays in the browser, and no signup is needed. It checks only the SQL you paste and is not a full security audit.
- [PaidCheck Stripe Restricted Key Checker](https://paidcheck.app/tools/stripe-restricted-key-checker) - Free, stateless read-only checker that verifies whether a Stripe `rk_` restricted key has the permissions needed to audit billing and subscription sync for Supabase apps.
- [Chumbo](https://github.com/elsheppo/chumbo) - Open-source TypeScript framework, `@supabase/middleware` helpers, and CLI for building end-user Streamable HTTP MCP servers, inline `ui://` MCP Apps, and branded CLIs on Supabase Auth, Postgres, and RLS; includes `npx chumbo doctor` to diagnose gateway `verify_jwt`, OAuth 2.1 discovery, signing keys, Postgres `42501` Data API grants, and two-user RLS isolation on any Supabase MCP endpoint ([docs & guides](https://chumbo.dev/)) (MIT).
- [All About It security check](https://all-about-it.net/ai-app-security-check/) - Free passive check of a deployed Lovable, Bolt or v0 app: paste the URL and it looks for `service_role` and other secret keys in the browser code, public `.env` and `.git` files, source maps and missing security headers. It never queries the database, so it does not test RLS; no signup, found keys are masked.
- [cirvix-rules](https://github.com/Cirvix009/cirvix-rules) - GitHub Action and CLI that reads the diff of a pull request and flags new tables without row level security, `USING (true)` policies, and `service_role` keys in code or behind `NEXT_PUBLIC_`. Pattern based, no account and no database connection (MIT).
- [Lukas Labs Supabase RLS & Secret Checker](https://lukaslabs.top/playground?tab=rls) - Free, zero-signup checker running 100% in local browser RAM to scan pasted Supabase SQL migrations and client JS snippets for tables missing `ENABLE ROW LEVEL SECURITY`, permissive `USING (true)` policies, and leaked `service_role` keys. Also offers an optional MIT zero-build stdio MCP bridge ([lukaslabs-vibe-security-mcp](https://github.com/oneguo-boop/lukaslabs-vibe-security-mcp)) forwarding to a hosted Pay-Per-Event Apify Actor for read-only live PostgREST exposure probes.
- [Papan](https://github.com/alfajrd/papan) - Open-source live whiteboard for tutoring: put a PDF or blank page on the board and write on it together with students, who join by link with no account. Uses Supabase Realtime for live ink and presence, PostgreSQL functions with RLS, Storage for files and Auth for the tutor (MIT).
- [pg_cron Syntax Checker](https://jarbaslabs.dev/cron/pg-cron/) - Free browser check of a pg_cron / Supabase Cron schedule (5 fields, `$` for the last day of the month, `'30 seconds'` intervals) that explains errors, lists the next run times in a chosen `cron.timezone` and builds the `cron.schedule(...)` SQL. No sign-up.

###### If you want to add you project here, please create a [pull request](https://github.com/GiovanniSM20/awesome-supabase/compare) for it
