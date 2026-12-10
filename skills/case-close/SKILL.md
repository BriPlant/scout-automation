---
name: "case-close"
description: "Close/resolve approved DFM support cases by generating archive summary fields, selecting symptom/root-cause classifications, and submitting Resolve case. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
---

## DFM auth guardrails (global, mandatory)
- Centralized bootstrap: invoke `/connecting` once at flow start. Secondary flows must inherit that connection and must not run their own login bootstrap.
- Session-reuse-first gate (strict order):
  1. Validate existing DFM session in the current persistent browser context/profile.
  2. If invalid or expired, attempt token refresh in that same context/profile.
  3. If refresh fails, reopen the target org in the same context/profile and revalidate.
  4. Only if validation + refresh both fail may interactive auth/account picker run.
- Single-context guard: when a valid session exists, do not open a second browser window, browser context, or profile.
- Persistent profile/context requirement: keep one persistent DFM browser profile/context for all DFM work in this flow and any secondary flow.
- Org routing: preserve normal first-time login behavior; use US by default and perform required EU org handoff in the same persistent profile/context when EU routing is needed.
- Interactive-auth guardrail: interactive auth is allowed only after session validation and token refresh both fail; capture and report the exact reason.
- Required telemetry on every flow start (including secondary flows):
  - `auth_mode`: `reused` | `refreshed` | `interactive`
  - `dfm_profile_id`
  - `dfm_context_id`
  - `dfm_org`: `US` | `EU`
  - `interactive_reason` (required when `auth_mode=interactive`)


Use this skill when the user asks to close, archive, resolve, or case-close a DFM/OneSupport case after customer or archival approval.

Non-negotiable rule:
- NEVER close, resolve, archive, or mark a case-close task done if the DFM Resolve tab fields are blank.
- The case must have nonblank Symptom, Cause, Resolution, and Root cause classification/SAP selected before Resolve case is submitted.
- API-only CloseIncident is prohibited unless it is only the final submit step after the Resolve-tab data and classification are already populated and verified nonblank in DFM. Do not use CloseIncident as a shortcut to bypass the Resolve tab.
- A case-close task is not complete until post-close verification confirms: statecode/statuscode is resolved, Symptom is nonblank, Cause is nonblank, Resolution is nonblank, and root-cause classification/SAP lookup is populated. If any are blank, the task is blocked, not done.

Optimized close path - use this first:
1. Load and follow the `connecting` skill first. Reuse the authenticated OneSupport session at https://onesupport.crm.dynamics.com/.
2. Resolve the incident GUID through the Dynamics Web API: `/api/data/v9.2/incidents?$select=incidentid,ticketnumber,title,statuscode,statecode,_msdfm_rootcauseclassificationid_value,msdfm_caserestrictedattributesid&$filter=ticketnumber eq '<caseNumber>'`.
3. Open the record URL only once: `https://onesupport.crm.dynamics.com/main.aspx?pagetype=entityrecord&etn=incident&id=<incidentGuid>`. Wait only until `window.Xrm` is available and the header shows the case number; avoid broad snapshots unless needed.
4. Get the linked Case Restricted Attributes record from form context, not by broad table search: `Xrm.Page.getAttribute('msdfm_caserestrictedattributesid').getValue()[0].id`. The entity set is `msdfm_caserestrictedattributes`.
5. Generate case-specific closure fields from DFM/timeline/customer evidence:
   - Symptom: concise customer-facing technical symptom.
   - Cause: clear root cause or best-supported cause; do not overstate if unknown. If customer nonresponse prevents RCA, state that no current product defect was proven and identify the last supported owner/path.
   - Resolution: what Microsoft reviewed/recommended/delivered, what the customer confirmed or failed to provide, and why closure/archive is appropriate.
6. Patch the linked restricted-attributes record directly with nonblank HTML/text values for `msdfm_symptom`, `msdfm_rootcausedescription`, and `msdfm_resolution`. Verify the same record by ID immediately after PATCH. Do not search the full restricted-attributes table.
7. Select root cause classification quickly:
   - Prefer an exact cached/known classification ID+path from prior verified closures when it matches the case evidence and support area.
   - Otherwise query `msdfm_rootcauseclassifications` narrowly using `msdfm_fullpath` and active state/status. Avoid broad `contains` scans across all Power BI classifications.
   - If the UI already has a recommended root-cause button enabled, use it once and verify the resulting path.
   - Set the classification on the incident form using form context when possible: `Xrm.Page.getAttribute('msdfm_rootcauseclassificationid').setValue([{ id: '<guid>', name: '<name>', entityType: 'msdfm_rootcauseclassification' }]); await Xrm.Page.data.save();` Then verify `_msdfm_rootcauseclassificationid_value` on the incident.
   - Known verified fast-path example: customer-resolved Power BI rendering/image issue can use `0000468e-0004-0000-8b40-f50100000000` with path `Root Cause: Power BI V5/Embedded/Rest API/Power Shell/SDK/Embedded Power BI/Customer Configuration Issues/Rendering` when it is the closest active classification.
8. Only after restricted attributes and root cause classification are verified nonblank, click the UI `Resolve case` command and complete the `Resolve case` dialog with Status reason `Resolved` or the appropriate available status. Use `Save & Close` in the dialog. This preserves DFM workflow behavior while avoiding slow manual field entry.
9. Post-close verification must query:
   - Incident by GUID: `statecode/statuscode` is Resolved and `_msdfm_rootcauseclassificationid_value` is nonblank.
   - The linked restricted-attributes record by ID: `msdfm_symptom`, `msdfm_rootcausedescription`, and `msdfm_resolution` are nonblank.
   If incident-level restricted fields read null, that is expected in some forms; verify the linked `msdfm_caserestrictedattributes(<id>)` record from `msdfm_caserestrictedattributesid`.
10. Log/report the result only after both incident and linked restricted-attributes verification pass.

Fallback UI path - use only when the optimized path fails:
1. Go to the Resolve tab in DFM and fill all CritSit Resolve Details fields manually.
2. Select the best Root cause classification/SAP from the available DFM lookup/dropdown options. Prefer the most specific leaf that matches the support area and evidence. Do not leave `-Select-` or a blank value.
3. Save the case after populating the Resolve tab. Before clicking Resolve case, verify in the UI or API-backed form state that Symptom, Cause, Resolution, and Root cause classification/SAP are populated.
4. Click Resolve case only after all fields are populated. In the Resolve case dialog, verify required fields are present, Status reason is correct, and click Save & Close.
5. Post-close verification is still mandatory as described above.

Classification guidance:
- For Power BI capacity memory/resource-governance caused by model/capacity configuration, use: `/Root Cause: Power BI V5/Admin Tools & Functionalities/Capacity Management/Customer Configuration Issues` when available.
- For service-side product defects that were fixed and validated, choose the closest Product/Service issue or fixed-by-Microsoft classification available.
- For customer/environment/network/gateway configuration or customer nonresponse/archive cases, choose the closest customer/environment/configuration or no-customer-response closure classification available.
- Do not invent classifications. If no acceptable classification can be found quickly, stop with the exact closure fields and classification gap rather than spending excessive time in broad searches.

Blocked-state rules:
- If DFM access, linked restricted-attributes update, root-cause lookup selection, final Resolve dialog, or verification is blocked, append/report a blocked note with the exact reason and exact closure fields/classification recommendation. Do not mark done.
- Do not request JIT/case access just because the wrong profile/session is active. Follow `connecting`, reopen the case through the proper OneSupport support-auth path, and retry first.
- Do not send external messages unless the user explicitly asks and confirms exact content.
