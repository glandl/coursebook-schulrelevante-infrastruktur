# Tasks and roadmap

Legend: [ ] open, [x] done. See `01-decisions.md` for the reasoning.

## Open questions for the author
- [x] GitHub account or organisation name for the book (`baseURL` set to glandl.github.io)
- [ ] Earliest session in which the Proxmox/Hyper-V server is ready
- [ ] Student hardware (poll in session 1)
- [ ] Portfolio submission deadline after 14.12
- [ ] Which free exercise and homework scenarios per chapter (Claude proposes, author decides)

## Phase 1: Skeleton (next, before 05.10)
- [x] `hugo.toml`: title, languages de (default) and en, `baseURL` placeholder, Relearn settings (Mermaid, search, print)
- [x] Content tree `content/de` and `content/en` with six chapter folders, same structure
- [x] Archetype for chapters and for pages (learning goals, theory, lab, exercise, documentation task, security box, sources)
- [x] Homepage, "About" (author credit, licence, machine-translation note), rubric page, glossary DE<->EN
- [x] GitHub Actions workflow publishing to the `gh-pages` branch (untested until first push)
- [ ] README with local build instructions
- [x] Separate `00-documentation` reference chapter with six technique pages, linked from the sessions
- [x] Self-check pages and archetype removed (2026-10-03)
- [x] Replace placeholder `baseURL`
- [ ] Check glossary and rubric weighting

## Phase 2: Chapter 1 in German (due 05.10)
Status: all pages drafted (2026-10-03), lab untested. Details in `progress.md`.
Outline: why virtualisation in schools, hypervisor types and VM vs. container, lab 1 (Linux VM, snapshots, clones), container basics, lab 2 (Docker Compose with Moodle or Nextcloud), VM vs. container decision guide, content of `00-documentation/markdown-git` (Markdown/Git/PR), which is needed in session 1, homework (about 2 h), security box.
- [x] Draft of chapter 1 and of all six `00-documentation` pages (DE), Mermaid section in `markdown-git`
- [ ] Verify commands (lab end to end), set "getestet am"; until then flagged "ungeprüft"
- [ ] Author review

## Phase 3: Portfolio template (before the first graded submission)
- [ ] Check what classroom50.org needs (template visibility, layout, naming)
- [ ] Template repo with one folder per chapter and a task README each, plus an `assets/` folder
- [ ] Link from the book's documentation and homework pages

## Phase 4: English chapter 1, then chapters 2-6
One chapter per about two weeks, each ready a few days before its session. Each chapter: German draft, author review, English version, author review.
- [x] Ch. 1 English draft of chapter 1 and `00-documentation` (author review open)
- [ ] Ch. 2 Netzwerktechnik I (19.10): German draft done 2026-10-05, lab Part 3 moved to Packet Tracer 9.0.1 and homework revised 2026-10-18, EN homework translated 2026-10-18. Open: test the lab in 9.0.1, author review, EN for the other pages
- [ ] Ch. 2: students need a NetAcad account and Packet Tracer 9.0.1 before 19.10 (preparation checklist updated)
- [ ] Ch. 3 Networking II (16.11): **self-study, nothing graded, DE master + EN mirror** (decision 2026-11-15)
  - [x] Rewrite the garbled DE pages (2026-11-15)
  - [x] Optional lab with solutions, marked "freiwillig"
  - [x] DE homework, documentation task and exercise pages removed
  - [x] EN mirror, EN homework/exercise/documentation pages removed (2026-11-15)
  - [ ] Test the VLAN/ACL lab in Packet Tracer 9.0.1
  - [x] Windows Server install and the 16.11. slot: resolved by the server-roles block (servers run on Proxmox)
  - [x] Update the rubric/portfolio requirements: no chapter 3 doc task or homework (portfolio table in `rubric.md`, 2026-12-06)
  - [ ] Confirm the peer check of the role runbook by another team until 30.11. (added to the ch4 documentation page, not yet agreed)
- [ ] Ch. 4 Serverrollen: Windows und Linux (16.11. + 23.11., decision 2026-11-15)
  - [x] DE for 16.11.: `_index`, learning goals, Proxmox access, 8 role cards, documentation (role runbook), presentation, security, sources
  - [x] DE by 23.11.: `integration.md`, `ad-cs-demo.md` (2026-11-15, untested)
  - [ ] Lecturer: prepare `.18` (domain member, AD CS) and `.29` (step-ca installed) before 23.11.
  - [x] EN mirror of chapter 4 (2026-11-15, author review open)
  - [ ] Lecturer: run `planning/proxmox/setup-permissions.sh`, remove the broad student ACLs, create the VM shells for `.23` (Samba AD) and `.27` (FOG) plus two deploy targets, snapshot `clean-start`
  - [ ] Lecturer: test clients (Windows 11 Enterprise Eval, Debian 13 Xfce VM) as templates, note their MACs for the DHCP team
- [ ] Ch. 5 Client- & MDM (07.12) — identity and devices incl. BMB services (decision 2026-11-30)
  - [x] DE pages: `_index` (timetable), learning goals, theory (identity chain, device initiative, Technischer Kinderschutz, Eduthek paragraph), lab (simulated ID Push CSV import, GPO incl. Kinderschutz, Intune walkthrough), Linux comparison (`linux.md`, replaces `exercise.md`), documentation task, homework, security, sources (2026-12-06, untested, author review open)
  - [ ] Author review DE ch5; check the facts marked "ungeprüft" (ID Push internals and Samba/OpenLDAP support, Intune trial limits, enrollment flow, eduvidual login)
  - [ ] Lecturer: copy `idpush-sim.csv` to `C:\Labor\` on `.12` and `/srv/labor/` on `.23` (format on the lab page, Unix line endings); harmless test `.msi` in `C:\Labor\` on `.17`; Edge offline installer as spare
  - [x] Preparation checklist: Next-Exam 2.1.3 teacher **and** student app for 14.12. (2026-12-06; check the version string, third-party listings show 2.1.0.x)
  - [ ] Lecturer: CSV for the ID Push simulation (users, roles, classes)
  - [ ] Lecturer: check AD DS `.12` and Samba AD `.23` still run after the block; domain-joined test clients
  - [ ] Intune trial tenant insurance (pre-created tenant + screenshots)
  - [ ] EN mirror after author review
- [ ] Ch. 6 IT-Sicherheit & Datenschutz plus capstone (14.12) — decision 2026-11-30
  - [x] DE pages: `_index` (timetable), learning goals, theory (legal frame, DPU), Next-Exam lab in pairs, security-review checklist + GUI ACL section (`security-review.md`, replaces `exercise.md`), capstone (updated requirements, ADR on the ID Push target), documentation task (processing-register entry for Next-Exam, part of the capstone), security, sources (2026-12-06, untested, author review open)
  - [ ] Author review DE ch6 incl. legal review of the theory page (responsibility table is a working hypothesis); decide the capstone deadline
  - [ ] Lecturer: travel router without client isolation for the Next-Exam pairs; test that autodiscovery works on it
  - [ ] Lecturer: test run of Next-Exam 2.1.3 (Windows, macOS, Linux AppImage), fallback on `.19` + test clients
  - [x] Update rubric / portfolio requirements: no VLAN plan, no ch3 doc task (2026-12-06)
  - [ ] EN mirror after author review

## Rules for every chapter (learned from chapter 1)
- [ ] Session timetable in the chapter `_index.md` sums to 255 min (08:45-13:00) including two 15-min breaks, net about 3 h 45 min
- [ ] Check lab durations against the timetable before writing the lab (chapter 1: lab parts 0-3 = 135 min)
- [ ] Keep DE and EN in sync after every change (same files, same numbers, e.g. IP plan prefixes)
- [ ] Where steps differ per virtualization platform, use tabs with `groupid="vm-platform"` and the tab titles `VirtualBox`, `Linux: virt-manager`, `macOS: UTM`, `Windows: Hyper-V`

## Later
- [ ] Competency list in the book, mapped to the learning goals
- [ ] Link check for all `sources.md` pages
- [ ] Final portfolio rubric and grading procedure
- [ ] Legal review of the DSGVO/Jugendschutz chapter
