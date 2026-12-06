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
  - [x] **Rework after decision 2026-12-06 ("Rights lab, demos and IT documentation"), done 2026-12-06, untested:** timetable, learning goals, theory (Kontobereitstellung into tenants, permission concept), lab (accounts by script, permissions on folders/shares/printers, GPO maps drive and printer), demo page (ID Push, Entra Cloud Sync, Intune, Kinderschutz GPO), `linux.md` as permission comparison, documentation task (permission matrix + change log), homework (Schul-IT-Dokumentation draft), security, sources
  - [ ] Author review DE ch5; check the facts marked "ungeprüft" (ID Push internals and Samba/OpenLDAP support, Intune trial limits, enrollment flow, eduvidual login)
  - [x] **Kinderschutz manuals (planned 2026-12-06, done 2026-12-06; per-platform table and "Basisschutz seit 01.04.2026" left out until the BMB manual is read):** two manuals the author named, not yet in the book.
    - Sources:
      - **BMB manual (Confluence):** https://bildungsministerium.atlassian.net/wiki/external/M2QyMmNiZTEzYTQ0NDZmYjgwYjY4ODU5YzU2MDcwYmU. It renders only with JavaScript, so Claude could not read it. Author: confirm the title and date, or paste the main points.
      - **Chromebook guide (Google Doc):** “Kinderschutz am Chromebook”, https://docs.google.com/document/d/1m1xkriQQb-IP9F0CnBDE92J6ztCjH3bTti0CCloK8JA. It is written by school IT admins (no publisher, no date), so cite it as a labelled practice example, not as a primary source. Its contents:
        - Basisschutz has been required since 01.04.2026.
        - Web filter: JusProg DNS through DNS-over-HTTPS.
        - URL blocking.
        - Apps: “block all apps, allow list”.
        - Devices: guest mode off, sign-in limited to the school domain, optional night schedule.
        - Opt-out runs **through the school**: a separate OU, or the parents' private Gmail on the allowed-users list.
        - A model letter to parents.
    1. **Resolved by the author 2026-12-06:** two opt-out paths. Automatic via the Bildungsportal if the school set it up; otherwise the school gets a mail and the IT manager removes the child from the Kinderschutz group. Wording fixed in ch5 theory/demo/security, ch6 theory, CONTEXT.md. Original note: ch5 theory section 4, ch6 theory section 4, the homework part C and the ch5 security page say parents switch Kinderschutz off **in the Bildungsportal**, based on the OeAD parent info. The Chromebook guide describes an opt-out through the school. Check the BMB manual: is the Bildungsportal route only for some platforms, newer than the guide, or both? Then fix the wording on all four pages.
    2. **ch5 `sources.md`:** add the BMB manual at the top of “Geräteinitiative und Technischer Kinderschutz”. Add the Chromebook guide below it, labelled as a school-authored practice example.
    3. **ch5 `theory.md` section 4:** cite the BMB manual as the reference for what is filtered and blocked. Add a short “per platform” table (Windows/Intune, iPad/MDM, Chromebook/Google Admin): web filter mechanism, app block, how the opt-out works. Use the Chromebook row as the example of a DNS filter (DoH), which shows the limit of the GPO approximation in the lab. Add “Basisschutz verpflichtend seit 01.04.2026” once the BMB manual confirms it.
    4. ~~ch5 homework part A~~: obsolete, the Kinderschutz homework was dropped (decision 2026-12-06).
    5. **ch5 demo page (Intune):** one sentence that the same policy exists for Chromebooks in the Google Admin console (link to the guide). No new lab part.
    6. **ch6 `theory.md` section 4** (and the ch5 demo page instead of homework part C): align the opt-out wording with step 1. Add as a processing-register point: on Chromebooks the school stores the parents' private Gmail addresses, which is an extra data category with an update twice a year.
    7. EN: later, together with the EN mirror after author review.
  - [ ] Lecturer: copy `content/de/05-client-mobile-device-management/lab/konten.csv` (master copy, also downloadable from the lab page; sample with 38 fictional accounts: 5 teachers, 2 admin staff, classes 1A/1B/2A; includes all accounts the lab names) to `C:\Labor\` on `.12` and `/srv/labor/` on `.23`
  - [ ] Lecturer, demo prep: Bildungsportal school area with ID Push without real names; Entra Cloud Sync agent installable on `.12` (outbound internet via `.254`) into the Intune trial tenant; screenshots as insurance
  - [x] Preparation checklist: Next-Exam 2.1.3 teacher **and** student app for 14.12. (2026-12-06; check the version string, third-party listings show 2.1.0.x)
  - [ ] Lecturer: check AD DS `.12` and Samba AD `.23` still run after the block; domain-joined test clients
  - [ ] Intune trial tenant insurance (pre-created tenant + screenshots)
  - [ ] EN mirror after author review
- [ ] Ch. 6 IT-Sicherheit & Datenschutz plus capstone (14.12) — decision 2026-11-30
  - [x] DE pages: `_index` (timetable), learning goals, theory (legal frame, DPU), Next-Exam lab in pairs, security-review checklist + GUI ACL section (`security-review.md`, replaces `exercise.md`), capstone (updated requirements, ADR on the ID Push target), documentation task (processing-register entry for Next-Exam, part of the capstone), security, sources (2026-12-06, untested, author review open)
  - [x] **Rework after decision 2026-12-06 (done 2026-12-06):** security review without ACL section (+ MFA, backup, documentation), theory + Rundschreiben 29/2024, capstone (README = Schul-IT-Dokumentation, new ADR question, Gymnasium Musterstadt), remove references to the dropped Kinderschutz homework
  - [x] Read Beilage 2 of Rundschreiben 29/2024 (“Vorgaben zum IT-Sicherheitskonzept”) and fill the ch6 theory paragraph marked ungeprüft (done 2026-12-06: six measures table, capstone, security review, sources)
  - [ ] Author review DE ch6 incl. legal review of the theory page (responsibility table is a working hypothesis); decide the capstone deadline
  - [ ] Lecturer: travel router without client isolation for the Next-Exam pairs; test that autodiscovery works on it
  - [ ] Lecturer: test run of Next-Exam 2.1.3 (Windows, macOS, Linux AppImage), fallback on `.19` + test clients
  - [x] Update rubric / portfolio requirements: no VLAN plan, no ch3 doc task (2026-12-06)
  - [ ] EN mirror after author review

## BMB IT standardisation and IT documentation (planned 2026-12-06)

The author asked to integrate the BMB rules for standardising school IT and its documentation, with the Bildungsdirektion in charge.

**Sources (read 2026-12-06):**
- **Rundschreiben Nr. 29/2024**, GZ 2024-0.507.870, 13.10.2024: “Neuerungen im Bereich IT-Standardisierung sowie IT-Beschaffungen; Vorgehen bei Security-Vorfall”.
  - Link: https://rundschreiben.bmbwf.gv.at/download/2024_29.pdf
  - Issued to all Bildungsdirektionen; distribution: **all Bundesschulen**; legal basis: IKT-Schulverordnung.
- **Beilage 1 “Vorgaben zur IT-Dokumentation (Version 1.0)”**
  - 2024 link: https://rundschreiben.bmbwf.gv.at/download/2024_29_beilage1_dok.pdf
  - BMB re-publication, created 2025-11-05: https://www.bmb.gv.at/dam/jcr:64493699-6df1-409d-9761-23c4be4d5382/it_standardisierung_dok.pdf
  - Sections: 1 Allgemein (Schulkennzahl, contacts: Direktion, IT-Manager/innen, IT-Systembetreuer/in, Schulwart; internal/external domain names; MDM device type) · 2 Netzwerk (room plan with cabling, firewall/router config, VLANs with ID/ports/IP/gateway/patch-cable colour, provider data, topology, port table) · 3 Domänendienste (Anmeldedienst, DHCP, DNS, RADIUS, deployment, print server, … AD group policies, scripts; per service: executing server + software) · 4 Hardwaretypen (servers, UPS, NAS, firewall, switches, APs, printers, building systems; per device: IP, credentials **location only, never in plain text**, room, description, model) · 5 Erläuterungen.
- **Beilage 2 “Vorgaben zum IT-Sicherheitskonzept”**: read 2026-12-06, https://rundschreiben.bmbwf.gv.at/download/2024_29_beilage2_siko.pdf
- **Online page:** bmbwf.gv.at/it-standardisierung (cited in the circular; check the current bmb.gv.at URL).

**Who does what (from the circular):**
- **Bildungsdirektion (Referat for IT-Systembetreuung):**
  - sets the configuration rules (server, firewall, switches, APs, Azure tenant) and the architecture/topology minimum standards (“jedenfalls einzuhalten”);
  - provides templates;
  - must approve purchases of servers/UPS, network components, IaaS, and IT contracts longer than one year;
  - can demand the documentation;
  - helps write the security concept;
  - must be informed at once of a security incident, together with the DSB.
- **School (Schulleitung, IT-Manager/innen):**
  - keeps the documentation complete and current;
  - grants access to it;
  - secures the operation of the core components (warranty or maintenance contracts);
  - has a security concept: MFA for privileged access reachable from the internet, hardware firewall + web filter, local backup.
- **Schulerhalter:** decides the technical design.

**Decided 2026-12-06** (see `01-decisions.md`, "Rights lab, demos and IT documentation"): option (a) for the school type with the Gymnasium Musterstadt as capstone school; capstone option (a); the IT documentation becomes the ch5 homework. Steps 0, 4 and 5 below are covered by the ch5/ch6 rework.

**Open point (was):** the circular covers **Bundesschulen** (AHS, BMHS). The course's example schools are a *Mittelschule* (Pflichtschule, ch5 homework, capstone) and the *Gymnasium Musterstadt* (ch2). Options:
- (a) state that the rules bind Bundesschulen and are good practice for Pflichtschulen, whose Bildungsdirektion/Land may have its own rules;
- (b) move the capstone school to an AHS.

Also check whether the Bildungsdirektion OÖ publishes its own templates (the course is in Linz).

**Plan, in order:**
- [x] 0. `01-decisions.md`: new section “BMB IT standardisation (2026-12-06)” with the decision on the open point and on the capstone question in step 5. Add terms to `CONTEXT.md`: *IT-Dokumentation (BMB)*, *Referat für IT-Systembetreuung*, *IT-Sicherheitskonzept*.
- [x] 1. `00-documentation/_index.md`: new section “Was Bund und Bildungsdirektion verlangen”. It maps the four sections of the BMB outline to the course techniques:
  - Netzwerk → network diagrams/IP plans and VLAN matrices;
  - Domänendienste → runbooks;
  - AD group policies → change logs;
  - Hardwaretypen → address tables.

  Add one line per technique page under “Einsatz in der Lehrveranstaltung”. State the rule on credentials (storage location, never the password), which the book already teaches.
- [x] 2. ch6 `theory.md`:
  - add Rundschreiben 29/2024 to the legal-frame table;
  - add a section “Standardisierung: wer entscheidet was” (Bildungsdirektion / school / Schulerhalter, purchases, templates);
  - security concept with its three minimum points;
  - incident procedure: inform the Referat and the DSB at once, next to Art. 33 GDPR.
- [x] 3. ch6 `security.md`: incident row cites the circular. ch6 `security-review.md`: MFA, local backup and the documentation itself become checklist points, or a hint under “was fehlt”.
- [x] 4. ch5 `theory.md` section 4: the security concept asks for a hardware firewall + web filter **in the school network**, while Kinderschutz filters **on the device**. One paragraph on both layers. Optionally, ch5 lab part 2: note that GPOs are listed as “AD-Gruppenrichtlinien” in the BMB documentation.
- [x] 5. Capstone (decided: (a)):
  - (a) the capstone `README.md` follows the BMB outline as the “IT-Dokumentation” of the school, with the lab values: domains, servers, VLAN 50, services table with server + software, and credentials only as a storage location. Its other parts link from there;
  - (b) only a mapping table in the README.

  Recommended: (a). It reuses the existing parts, and students practise exactly the document a Bildungsdirektion can ask for.
- [ ] 6. ch4 `documentation.md` (role runbook, already due): one sentence that the runbook covers section 3 “Domänendienste” of the BMB outline. Optional, for the capstone revision.
- [x] 7. Sources: ch6 and `00-documentation` cite the circular, both Beilagen and the online page. `preparation.md`: nothing.
- [ ] 8. EN: with the EN mirror after author review.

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
