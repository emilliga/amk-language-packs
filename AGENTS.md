# Repository instructions

## Session work log

Work on this repository is logged in PWL, Emilio's local Project Work Log at `C:\Users\emili\Documents\PWL`, under the project ID `emilliga/adaptive-multilingual-keyboard`. Do not open GitHub issues to log sessions.

Before task work, stamp in once:

```powershell
powershell -NoProfile -File C:\Users\emili\Documents\PWL\tools\pwl-session.ps1 in -Project emilliga/adaptive-multilingual-keyboard -Tool "<Claude Code|Codex>" -Objective "<concrete objective>"
```

When work stops, even if partial or blocked, stamp out of the same session with what was done, progress, objectives achieved and links:

```powershell
powershell -NoProfile -File C:\Users\emili\Documents\PWL\tools\pwl-session.ps1 out -Session <file printed by in> -Task "<what was done>" -Progress "<step>","<step>" -Objectives "<achieved>" -Links "<https://...>" [-Minutes <active minutes> -Basis estimated]
```

Do not commit or push the PWL ledger: its 21:00 end-of-day check-in publishes it. If the PWL checkout is not reachable (for example in a cloud environment), put a timestamped stamp-in/stamp-out report in your final message instead. Do not include secrets or sensitive implementation details.
