# Prompt (verbatim from automation step)

Run an hourly Sev A tracker for Power BI and Fabric support queues.

Goal:
- Find all Sev A cases that came into the Power BI / Fabric CaseBuddy queues during the last hour, plus any currently visible Sev A cases still waiting or active in those queues.
- Produce a concise list of Sev A cases received, the customer, and whether the Sev A appears authentic/valid.
- Highlight repeat customers or patterns that may indicate CSAM/customer education opportunities.

Process:
1. Inspect the user's accessible CaseBuddy/DFM/CaseIQ case queues for Power BI and Fabric support queues. Use available Scout case skills/tools as needed, especially sev-a-validation guidance if available.
2. Filter to Severity A / critical cases in Power BI / Fabric queues from the last hour and any active Sev A cases currently visible in queue.
3. For each case, review the title, case details, business impact, production/user impact, deadlines, outage/trend indicators, escalation context, and whether the stated impact meets legitimate Sev A criteria.
4. Classify each case as one of:
   - Likely valid Sev A
   - Possibly valid Sev A - needs human review
   - Likely not valid Sev A
5. For each case, include: case ID, queue/product area, customer, short title, received/observed time, validation classification, and 1-3 evidence bullets explaining the decision.
6. Add a pattern section: repeat customers, repeated non-valid Sev A reasons, CSAM/customer education opportunities, and any cases needing urgent human review.
7. Do not send messages to customers, CSAMs, engineers, or Teams channels. This automation is reporting-only unless the user explicitly asks for outbound action in a separate confirmation.
8. If no Sev A cases are found, report that no Power BI/Fabric Sev A cases were found in the last cycle.

Keep the output concise and actionable. Prioritize accuracy over volume. If access to CaseBuddy/DFM/CaseIQ is blocked, state the exact blocker and what access/sign-in is needed.
