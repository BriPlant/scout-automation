---
name: "preheadless-connecting-backup"
description: "Backup snapshot of pre-headless auth guidance for support skills."
---

Snapshot created: 2026-11-10T13:45 ET
Purpose: Restore pre-headless descriptions if needed.

Updated-skill baseline descriptions (id | name | description):
1786567318859-6uern3 | coaching | Analyze an engineer's support cases and produce targeted coaching on backlog health, strengths, gaps, difficult work patterns, and concrete improvement actions.
1786640274652-nk9fa2 | sev-a-validation | Validate whether active Severity A support cases are legitimate based on business impact, production/user impact, deadlines, and trend/outage signals.
1786641960723-vrrf88 | mitigated-watch | Handle Mitigated cases, including 48-hour stakeholder updates and twice-weekly ETA updates when pending bugfix.
1786641965077-hcvcxy | fqr | Generate quality FQR, problem statement, scoping review, and action plan for Initial Contact or Pending support cases.
1786641962913-95y9og | scoping | Handle intake, FQR, problem statement, 4 Ws, scope clarity, missing questions, action plan, and customer email plan for early lifecycle cases.
1786641966581-6bp0fj | fruit | Handle low-complexity support cases where active troubleshooting thought is not required, including waiting-state follow-ups and mitigated/pending-fix cadence updates.
1786725475266-guvho3 | aged-cases-per-engineer | Deep-dive an engineer's aged support cases using DFM as the source of truth and produce an engineer-named HTML dashboard with status, blocker, next action, and ready-to-send templates.
1786992835942-kkiqnv | follow-up-in-dfm | Open a DFM case, reply-all to the latest email, and stage a generated follow-up message in the DFM email chain for engineer review.
1786647609127-vlc9q2 | heartbeattop5 | Generate a daily Top 5 priority action list for each engineer's assigned support cases based on backlog urgency, severity, customer impact, SLA risk, stale follow-ups, and product-team dependencies.
1787085494921-p974xn | fts | Run the FTS (Follow the Sun) case handover flow for Power BI/Fabric support cases using provided case IDs, validating transfer eligibility and recommending receiving engineers from schedule and assignment-capacity sources.
1787159165712-22wbde | outage | Generate customer-facing outage communications for support cases from incident/outage details, with safe wording, SLA-friendly updates, and no internal-only identifiers or confidential notes.
1786727105329-60mnwr | mycases | Deep-dive Brittany's assigned support cases using DFM as source of truth, generate Bricases dashboard, draft close-driving next-action templates, and prepare DFM-tracked replies for confirmation.
1787078823929-5xvu3t | run-my-backlog | Process a provided DFM support-case backlog from oldest to newest, decide which pending cases need action today, and prepare approval-gated next actions toward closure.
1786734443580-tww16r | case-close | Close/resolve approved DFM support cases by generating archive summary fields, selecting symptom/root-cause classifications, and submitting Resolve case.
1786980906033-z25v10 | connecting | Establish and reuse a DFM/Dataverse authentication connection using approved DFM-capable accounts, shared across DFM-backed workflows.
1787086729651-vfyspe | auto-jit | Request DFM/DTM JIT access for provided support cases for approved engineers and report per-case approval status.
1787595986004-pz3zfe | oof-assign | Assign OOF support cases to backups using DFM case deep-dive status, product skill fit, current caseload caps, GCC entitlement, and TA routing rules.
1788899777048-ezgb22 | km-gap-finder | Identify recurring support scenarios lacking strong KM, troubleshooting guides, decision trees, or TSG coverage and draft proposed KM assets.
1788899777919-sqz0ho | capacity-saved-report | Measure engineer capacity returned by Scout and related automation across direct savings, acceleration, eliminated work, and prevented work.
1788899778932-zerz9x | toil-hunter | Detect repeated manual support work and convert it into candidates for Scout skills, scripts, automations, templates, documentation, DFM shortcuts, or product fixes.
1788899779791-0957kg | dsat-risk | Detect cases at elevated risk of DSAT, escalation, Sev A/911, or executive visibility and recommend recovery interventions before escalation happens.
1788899780714-kplebo | ir-watch | Identify cases at risk of missing or delivering poor Initial Response and draft substantive first-contact responses.
1788899781826-kai01v | tput-coach | Analyze an engineer's active backlog and recommend highest-value actions to improve support throughput while preserving customer outcomes and correct case handling.
1788901525712-rop3ee | pg-owner-finder | Resolve the actual PG, bug, IcM, Standpoint, or active engineering owner for a blocked support case before any follow-up is drafted.
1786641956471-9sxklg | pg-icm-follow-up | Manage Waiting for Product Team cases by checking DFM, Teams, IcM status, customer cadence, and PG idle follow-ups.
1786728061828-zf0hnz | icm-dive | Deep-dive support cases with IcM/PG dependencies to classify cadence-only versus active-blocked IcMs, confirm ETAs, owners, and update cadence.
1788896912961-rylfyu | teams-push | Deep-dive provided DFM support cases, identify who needs a Teams ping to move each case forward, and stage review-only Teams chat drafts with case-specific next actions.
1788899774802-3b9ws8 | case-patterns-to-product-fixes | Cluster support cases into product improvement opportunities backed by customer impact and support-cost evidence.
1788899776032-bn5dit | pg-okr-dashboard | Create a Support-to-Product accountability view for PG dependencies, stale bugs/IcMs, repeat escalation themes, deflectable IcMs, and OKR candidates.
1787167841219-cgs2sc | add-status-note | Deep-dive DFM cases, generate readable status notes, and save approved notes with rich-text spacing and evidence-specific aging/blocker history.
1788980135082-4r53z7 | gov-access-setup | Bot-style walkthrough for setting up Microsoft government access including SAW/Cloud SAW, FedNet/GCC-H prerequisites, PME/AME accounts, YubiKey certificates, JIT access, Kusto Explorer for SAW, and related gov-support tooling.
1786976422763-vu7pwk | this-week | Build a proposed weekly support workload dashboard/calendar for one engineer, including a dedicated TS Cases tab for active Troubleshooting cases with deep evidence, Kusto/log/repro analysis, past-case/IcM links, and final resolution recommendations.
1788899773669-6257jq | next-best-action | Orchestration brain that evaluates a support case or backlog and decides which Scout skill or combination of skills should run next.
1787001291564-ljgela | kusto | Investigate Power BI/Fabric support issues using KustoAI-style backend telemetry, WABI/PBIP/PQO/IcM cluster mapping, request/activity correlation, capacity/query diagnostics, logs, client telemetry, and concise outcome writeups.
1789072848469-28tbbh | cba | Could Become Aged flow: deep-dive support cases at or under 20 days old, predict which cases may age unnecessarily, identify waiting/PG/troubleshooting drivers early, and stage concrete DFM/Teams/customer/PG actions to accelerate closure.
1789140151357-ixe3iw | teamagedbacklogdashboard | Create a team-wide age-factors-only support backlog dashboard with per-engineer homepages, average age anime face state, kawaii commentary, CBA case prevention plans, and review-only action queues.
1789502633917-q851km | sort-through-pings | Parse informal Teams/email pings that mention support cases, find the referenced cases, decide the needed action for each, and stage review-ready follow-ups, closures, or owner escalations.
1789762877093-74fehd | case-issues | Review provided engineers' support cases for meaningful closure acceleration, flag process gaps, and drive troubleshooting, PG/IcM, meeting, TA, and note-quality actions.
1790180384983-sgxrmx | walkabout | Half-hour support backlog walkabout that scans the morning daily case list, finds up to two actionable case-help opportunities, and stages approval-gated customer, DFM, Teams, PG/IcM, or troubleshooting actions.
1790184253656-4dl4tf | wednesday-pg-push | Wednesday Aggressive Approach flow for PG/IcM-blocked engineer cases: review JIT-requested cases, identify PG blockers, summarize IcM needs, and stage owner Teams pings when PG updates are stale.
1786641949804-k5y9j8 | troubleshooting | Generate action plans and troubleshooting steps for cases actively in Troubleshooting status using DFM, Teams, Wikis, IcM, and similar cases.
1789752190953-pxkq4u | caseiq-companion | Headless CaseIQ bridge for Scout with CaseIQ pack routing plus ADO, IcM, EagleAI, Bluebird, wiki, and DTM fallback handling.

Restore guidance: for any updated skill, copy its original description from this snapshot back into m_update_skill description.
