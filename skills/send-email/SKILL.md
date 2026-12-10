---
name: "send-email"
description: "Send approved support-case follow-ups via Outlook Web UI automation with TrackingID subjects and sent-item verification."
---

When the user asks to send support-case follow-up emails, always use this flow:
1) Exclusions first: do not send excluded case IDs.
2) Deep-dive each case in DFM (or latest DFM-backed case artifact) before drafting.
3) Draft case-specific email body (not generic): exact blocker/state, exact asks/evidence needed, and next step.
4) Subject must include case tracking in this format: TrackingID#<caseId>.
5) Pull full recipients from case thread/history + case contacts, preserving To and Cc.
5a) Enforce tracking CC by case region/org:
    - WW/US cases: include `supportmail@techsupport.microsoft.com`
    - EU cases: include `supportmail-eu@microsoft.com`
5b) Do not replace tracking CC with engineer addresses. Engineer aliases (for example `kashockl@techsupport.microsoft.com`) are only added when explicitly requested for that send.
5c) Before sending, verify the final CC list still contains the correct region tracking mailbox for the case.
6) Sender identity is Brittany only; never draft as another engineer.
6a) Always send from the `brplant@microsoft.com` mailbox/account in Outlook Web. Do not send from `brplant@techsupport.microsoft.com`.
6b) Before clicking Send, verify the active From account is `brplant@microsoft.com`; if it is not, stop and switch accounts/mailbox first.
7) Signoff must be exactly one of: "Microsoft Support" or "Brittany Plant"; no extra text after signoff and no duplicate signoff.
8) Show full draft for each case (Subject, To, Cc, full body) and wait for explicit approval.
9) Send path must be Outlook Web UI automation (human-like compose/send), not Graph/WorkIQ send and not DFM send when label policy blocks those paths.
10) Prefer Reply All on the case thread; if unavailable, create a new email preserving approved subject/recipients/body/TrackingID.
11) Send one-by-one (never bulk).
12) Verify each sent item by subject containing TrackingID#<caseId> in Sent Items and report per-case result.
