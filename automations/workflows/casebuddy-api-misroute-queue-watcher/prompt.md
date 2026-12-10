# Prompt (verbatim from automation step)

Run the fixed headless CaseBuddy Global Misroute watcher script:

`powershell -NoProfile -ExecutionPolicy Bypass -File "C:\Users\brplant\AppData\Local\CaseBuddy\ScoutGlobalMisrouteWatcher.ps1"`

Return the script output exactly. If and only if the output begins with `MATCH: Americas Power BI/Fabric misroute found`, call `m_send_teams_message` with that exact output text before ending the run. If the output begins with `No confirmed matching...` or `BLOCKED:`, do not send Teams unless it is a MATCH; just return the output for run history.

The script is read-only. It decrypts the CaseBuddy Global Misroute Queue cache, uses the support identity `brplant@techsupport.microsoft.com` through MSaaS Case API with Windows broker token support, classifies only confirmed Americas Power BI/Fabric product fields, and avoids customer descriptions/private details.
