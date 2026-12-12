# Michel Pomares

Full-stack developer in sports results and live broadcast graphics. Lead frontend developer
on a competition and results platform. I write on-air graphics in Vizrt, and I build the tooling
that lets AI coding agents work safely in a real team.

## Highlights

- **500 merge requests, 439 merged, all peer-reviewed**, across 7 projects in ~17 months
  (Jul 2025 – Dec 2026).
- **Lead frontend developer on a competition and results platform:** tournament formats, start
  and result lists, imports, PDF printouts and a medal table. Also substantial work on its .NET backend.
- **Built a family of on-air football analysis graphics** in Vizrt for a touch-screen
  product, plus the web app and backend that feed them.
- **Built the AI-assisted workflow my day-to-day work runs on:** review agents, acceptance
  checks and guardrail hooks, so agent-written code is reviewed and verified before it reaches a
  merge request.

## Tech stack

| Area     | Technologies                                                        |
| -------- | ------------------------------------------------------------------- |
| Frontend | React 19, TypeScript, Vite, shadcn/ui, dnd-kit, i18next (DE/EN)     |
| Backend  | .NET 9, NestJS, Deno, Supabase (PostgreSQL / PostgREST), RabbitMQ   |
| Graphics | Vizrt (Viz Artist / Viz Engine) scene and control scripting         |
| Tooling  | Gotenberg (server-side PDF), GitLab CI, merge-request review        |
| AI       | Claude Code: custom skills, subagents, hooks, plugins, review pipelines |

## Projects

### Competition and results platform (main project)

A platform for planning competitions, running them and publishing results. I was its lead frontend
developer and also worked on the backend.

- **Competition formats:** Swiss system, round-robin and knockout brackets, plus wizards for
  splitting entrants into divisions and setting who advances.
- **Start and result lists:** configurable columns saved per discipline, drag-and-drop ordering,
  columns filled from earlier results (with a preview before anything is applied).
- **Lanes and start order:** lane assignment with preview, outer-lane handling, drag to swap
  lanes, team and relay members shown with gender and age.
- **Imports:** CSV and XLSX with a preview run that changes nothing, validation and fuzzy name matching.
- **Printing:** server-side PDFs of start lists, result lists, blank scoresheets, rosters and
  bib assignments. Several heats can go into one print, and every printout has the same result-code legend.
- **Medal table:** a federation and delegation table counting places one to eight, with filters and
  PDF exports.
- **Assignment tools:** bib numbers, lanes, staff.
- **Backend:** .NET 9 API over Supabase/PostgREST: migrations, permission checks, batched
  queries for large datasets.
- Full German/English interface.

### Touch-screen football analysis graphics

Vizrt scene and control scripts plus the companion web app for an on-air analysis product
that presenters drive from a touch screen.

- Built the analysis graphics family: average positions, attacking and action zones, pass and shot
  plots, heatmaps, comparisons, standings, multiview and social-media graphics. Each graphic is
  a state machine that listens on a shared data channel.
- Built a backend that caches the data provider's analytics and fills every graphic from the
  broadcaster's own figures.
- Built bookmarks that save a graphic's on-air state and bring it back from the touch wall.
- Wrote the checks for scene deliveries and the documentation for each graphic.

### Live football broadcast apps

- Extended the in-game graphics app for a new club client. The app can now be configured per client:
  lower thirds, matchday phases, lineups and substitutions. Built test-first.
- Hardened the live-data connector: reconnects, payload guards, and errors that stay out of the
  graphics on air.
- Built React control apps with NestJS services for tactical lineups and other on-air graphics.

### Biathlon broadcast graphics

- Moved the NestJS service to a new version of the live results API.
- Added relay shooting analysis, the shooting hit picture, a start-list table with photos and a
  workflow for checking athlete names.

### Real-time data hub and shared libraries

- Fixes in the hub itself: socket keep-alive, concurrent writes, data flow that recovers after errors.
- Maintenance of shared React component libraries used across the broadcast products.

## AI-assisted engineering

Since early 2026 I have built most features with AI coding agents (Claude Code). I also built the
tooling that keeps their changes planned, reviewed and verified:

- **Review agents by area:** a review skill splits a change by area (operator UI, data parsing,
  graphics output, deployment, client configuration). Each area goes to its own reviewer agent with
  written rules, 20+ reviewers in total. A commit gate allows only the exact working tree that was
  reviewed to be committed.
- **Acceptance checks:** an independent agent traces each requirement of the ticket through the
  diff, tries inputs that would break it and saves the evidence per branch.
- **From ticket to branch:** four agents (triage, spec, build, review) take a ticket to a tested
  branch. The branch is reviewed through four lenses (code, security, UX, spec), and a person
  approves the commit.
- **Guardrail hooks:** pushes always ask first, remote environments are off limits, and a stale
  branch is flagged before the first edit. A merge request needs an assignee and a reviewer.
- **One workspace for many projects:** each feature branch gets its own git worktree, and a status
  report shows for each branch whether it is reviewed, verified, pushed or merged.
- **Design rounds:** screenshots of the running app with the proposals drawn on them, gathered into
  one review page per sprint.

## Numbers

| Project                              | Commits   | MRs authored | MRs merged |
| ------------------------------------ | --------- | ------------ | ---------- |
| Competition and results platform     | 1,492     | 306          | 256        |
| Football analysis graphics           | 757       | 139          | 132        |
| Live football broadcast apps         | 222       | 19           | 17         |
| Biathlon broadcast graphics          | 159       | 27           | 26         |
| Real-time data hub                   | 16        | 6            | 5          |
| Shared React libraries               | 8         | 3            | 3          |
| **Total**                            | **2,654** | **500**      | **439**    |

Commits are counted from `git log --author` across all my clones, de-duplicated by hash. Merge
requests are taken from the GitLab API (12 Dec 2026). The source code is private and belongs to my
employer and its clients. This page contains no code.
