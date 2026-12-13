# Universal Coding Agent Contract — JARVIS-PLATFORM

This repository is synchronized with Ratin's Second Brain in Obsidian:
- **Project Hub**: `10-Projects/jarvis-platform/jarvis-platform Hub.md`
- **Knowledge Graph**: `10-Projects/jarvis-platform/Graph Architecture.md`
- **Visual Canvas**: `10-Projects/jarvis-platform/jarvis-platform Architecture.canvas`
- **Memory CLI**: `agent-mem context jarvis-platform` · `agent-mem recap`

## 1. Cross-Agent Continuity Directive
ALL agents (Freebuff, Antigravity, OpenCode, Claude Code, Hermes, Cursor, Codex, Devin) working in this project MUST maintain context continuity:
1. **On Session Start**: Run `agent-mem context jarvis-platform` or review the live ledger below.
2. **On Session Conclusion**: Run `agent-mem recap --project jarvis-platform --agent <your_agent> --title "<title>" --summary "<summary>"` to synchronize subsequent agents.

## Live Cross-Agent Continuity Ledger (Auto-Synced: 2026-12-13 17:36)
> ALL coding agents (Freebuff, Antigravity, OpenCode, Claude Code, Hermes, Cursor, Codex, Devin) MUST review this shared ledger before answering user requests. If the user refers to recent conversations or tasks, this is the canonical history.

- **[2026-12-12] 🤖 `opencode` on `linux-migration`**: 2026-12-12 — 2026-12-12 — dotfolders backup folded in + 42-file secrets audit + zipgit hardened recap
  *Summary*: Folded the missing agent dotfolders into the backup: built D:\Linux-Migration-Backup\dotfolders\ (189 MB, 3782 files: .claude 84MB transcripts, .cline 53MB sessions+SQLite, .zcode, .manus, .agents, .agent, .gemini/con...
- **[2026-12-12] 🤖 `opencode` on `linux-migration`**: 2026-12-12 — 2026-12-12 — Linux Migration Restore Kit built + Ubuntu 26.04.1 ISO verified recap
  *Summary*: Recovered Antigravity's last conversation ('Linux Installation Migration Plan', bfd6c0dc, 143 steps) from ~/.gemini/antigravity/conversations SQLite DBs. Confirmed its artifacts: linux-migration-plan.md (5 phases), D:...
- **[2026-12-12] 🤖 `antigravity` on `vakilos-source`**: 2026-12-12 — Live Production Browser E2E Certification & DPDP Erasure Fixes recap
  *Summary*: Executed full real-user browser test plan on https://vakilos-alpha.vercel.app against live Supabase (vakilos). Fixed missing VITE_PUBLIC_APP_URL CSRF 503 block, detached Supabase .rpc binding in verify.functions.ts an...
- **[2026-12-12] 🤖 `antigravity` on `vakilos-source`**: 2026-12-12 — Vercel Production Deployment Live & Verified (vakilos-alpha.vercel.app) recap
  *Summary*: Resolved Vercel TEAM_ACCESS_REQUIRED block by matching local git author email to ratinsharma545@gmail.com (commit cb20e62). Deployed VakilOS to Vercel production (dpl_898tBaLUyz5t2u2TnbAfwU1QbJbU, READY). Verified GET...
- **[2026-12-12] 🤖 `antigravity` on `vakilos-source`**: 2026-12-12 — Live Supabase RLS Verification, Dependency Upgrade (0 HighCritical CVEs) & Vercel Deploy recap
  *Summary*: Verified live Supabase anon isolation, cross-tenant RLS isolation, append-only audit_logs, >1 MiB PDF upload, and DPDP consent_log preservation on user erasure. Upgraded @tanstack/react-start, vite, zod, and vitest to...
- **[2026-12-11] 🤖 `antigravity` on `vakilos-source`**: 2026-12-11 — Provisioned Live Supabase Project (vakilos) & Applied Full Schema recap
  *Summary*: Created Supabase project vakilos (jjcnicxrpfndgeytlxkl) in ap-south-1 under Ratz00007's Org, applied all 33 migrations (31 RLS-enabled tables, 2 private storage buckets, audit hash chain, redacted get_filing_verificat...

- *Unified Memory CLI*: Run `agent-mem context <proj>` or `agent-mem search "<query>"` to load deeper history.
- *Central Vault*: `C:\Users\ratin\Documents\Obsidian Vault`


## 2. Graph Architecture & Core Abstractions
Consult `graphify-out/GRAPH_REPORT.md` or `10-Projects/jarvis-platform/Graph Architecture.md` for community structure and God Nodes before performing large refactors. Run `graphify update .` after touching code files.
