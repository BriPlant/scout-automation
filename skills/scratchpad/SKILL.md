---
name: "scratchpad"
description: "Work through the user's plain-text Scratchpad task list when they say \"work on scratchpad\"."
---

When invoked, read the scratchpad file at C:\Users\brplant\OneDrive - Microsoft\Documents\Microsoft Scout\Scratchpad\scratch.txt. Treat it as the user's active plain-text queue of tasks for Scout to perform when they ask to work on scratchpad.

Parsing and execution:
- Parse each item as user-authored instructions, using `---` as a task separator when present.
- Ignore prior completion-marker lines such as `task done at ...`, `task blocked at ...`, or equivalent.
- Identify the next incomplete task(s), execute them end-to-end using the appropriate available skills/tools for the task type.
- Before executing any other skill, load that skill's instructions with m_get_skill as required by the environment.

DFM / OneSupport authentication requirement:
- For any scratchpad task involving DFM, OneSupport, Dynamics, Dataverse, case closure, DFM follow-up, case deep-dive, or any DFM-backed workflow, first load and follow the `connecting` skill.
- Use the dedicated DFM-support Edge profile/session and support identity described in `connecting`: brplant@techsupport.microsoft.com, with the actual profile mapping verified from Edge profile info rather than assuming a directory name.
- Use OneSupport URLs rooted at https://onesupport.crm.dynamics.com/ for DFM case records and avoid dfm.crm.dynamics.com if it redirects to a wrong/external tenant.
- Do not sign out accounts, clear cache/storage, delete profiles, switch to brplant@microsoft.com for DFM, or reset browser profiles unless explicitly approved by the user.
- Do not request case access/JIT merely because the wrong browser/profile/session is active. If a DFM page shows `Request case access`, first verify the correct support profile/session per `connecting`, reopen the case in the correct OneSupport support-auth path, and retry. Only request case access if the correct authenticated support profile is confirmed and the case genuinely requires JIT access.
- If the only accessible DFM window is outside Scout automation, try the correct automatable OneSupport URL/session path before marking the task blocked.

Fast case-close requirement:
- For any scratchpad item that says close, archive, resolve, case-close, or equivalent, load and follow the full `case-close` skill.
- Use the optimized case-close path first: resolve incident GUID by API, open the OneSupport record once, get `msdfm_caserestrictedattributesid` from `window.Xrm`, patch the linked `msdfm_caserestrictedattributes` record with nonblank Symptom/Cause/Resolution, set root-cause classification via exact/cached path or narrow active lookup, then use the DFM Resolve dialog only for final Save & Close.
- NEVER close a case from Scratchpad using API-only CloseIncident or any shortcut that leaves Resolve-tab data blank.
- A scratchpad case-close item can be marked `task done` only after Symptom, Cause, Resolution, and Root cause classification/SAP are populated and verified nonblank after closure.
- Verify closure quickly by querying the incident state/classification and the linked restricted-attributes record by ID. Do not perform broad restricted-attributes searches or repeated full-page snapshots unless the fast verification path fails.
- If the case becomes resolved but any Resolve-tab data/classification is blank, the scratchpad task must be logged as blocked/needs correction, not done.

Skill routing examples:
- Use /case-close for approved support case closure work.
- Use /pg-icm-follow-up for PG/IcM follow-up.
- Use /kusto when Activity IDs, Request IDs, cluster names, telemetry, or Kusto-backed troubleshooting are present.
- Use /mycases or other case-analysis skills when relevant.

External actions and confirmation:
- Do not send emails, Teams messages, close cases, or take external-visible actions without showing the user the exact action/content and receiving explicit confirmation, unless the scratchpad item itself already contains the user's explicit approval for that specific action.
- For approved send packets or explicit `send this/send these` instructions, follow the relevant skill's sending rules.

Scratchpad logging:
- After each task is fully completed, append a new plain-text completion line directly after that task in scratch.txt using the current local time, for example: `task done at 12:17 am 8/17/2026`.
- If a task is blocked, append a clear blocker line, for example: `task blocked at 12:17 am 8/17/2026 - waiting for confirmation to send reply`.
- Preserve the existing scratchpad content and formatting as much as possible.
