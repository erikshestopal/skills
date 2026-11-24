---
name: principle-prove-it-works
description: "Apply after completing a task, before declaring done. Verify against the real artifact (run the feature, read the actual value, inspect the diff), not a proxy, self-report, or 'it compiles.'"
---

# Prove It Works

Verify every output by checking the real thing directly: run the feature, read the actual value, inspect the diff. Proxies (file mtimes, self-reports, cached output, "it compiles") do not count. When a check fails, suspect the observation method before the system.

Script the check when you can. A deterministic script that reruns the comparison beats a one-time look.

For an API, Gateway or other service change, the script is plain bash that the reviewer runs in the thread's Terminal:
- Make every request a real `curl` call against the running stack.
- For each request, print the exact `curl` command with tokens shown as `$NAME`, then the HTTP status, then the response through `jq`.
- Before each step that tests a rule, print what to expect, such as `# Bob asks to be primary. Expect 409 primary_logged_in.`
- Set up the scenario's data with the same visible curl calls. When bash can't build a body, such as a signed protobuf upload, a small encoder may write it to a file, and curl still sends it.

Run the script yourself until every step shows what it should. Then give the reviewer the command and what each step returned. A report or Markdown write-up that a script or agent produced is not proof, and neither is a dev playground scenario built for the review. Proof stays in the thread. Never put it in a gist or any other outside paste service.

Keep its output where the human can see it, and commit it only when the trail must be auditable later (the **pstack:show-me-your-work** skill).
