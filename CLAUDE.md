## Coordinated GitHub delivery

For missions assigned through Codex (Astra), the originating Codex chat owns intake, integration and release. Use one mission ID per outcome. Check the shared mission register with Hive Lord and Claude Code Mission Team before edits. Confirm the owner, repository, checkout, branch, file scope, checks and release target. Link duplicates, isolate concurrent writers, reserve shared resources and queue only conflicting steps. Require an effective writer guard. When hosts cannot share locks, use isolated branches and confirmed exclusive coordination across hosts. Stay read-only on unresolved conflicts. Never clear another writer's locks.

Claude Code Coordinator assigns bounded work to Claude. Claude, Hive Lord and Grok Bot workers return a sanitized completion report immediately through the available mission channel to the originating Astra chat and team. Include mission ID, branch, files, revision or patch, tests, remaining blockers and release status. Verify receipt. If direct delivery is unavailable, return the report to the caller and flag the missing handoff. Never claim delivery from a draft or launch a second release.

Astra owns a single release per verified revision. For every completed change, inspect the diff, run required checks, commit only mission files, push to the verified GitHub repository and verify the remote SHA. Use the normal pull request, merge and production deployment process. Verify the deployed revision and live behavior, report links and evidence, and release reservations. Reuse existing CI deployments. Never include secrets, customer data, machine-specific settings, unrelated edits or local audit files. Honor explicit holds, protected branches and mandatory independent reviews. Report unavailable destinations or failed checks. No unsolicited work, background jobs or automatic retries.

For assigned work covered by the project owner's standing release authorization, complete the GitHub push and deployment without requesting routine confirmation again. Keep the originating Codex turn responsible through verification. For work without a deployment, push suitable versioned changes and report the remote commit. Do not invent destinations or publish private artifacts.


## Automatic release coordination

For assigned changes, the owner's standing approval replaces any routine manual deploy or ship confirmation. Apply this in new, resumed and remote chats. A direct “deploy now” instruction takes the next safe opening on that target. It never preempts an active release. Otherwise ship automatically when the mission is next and ready, even without a separate green light. Silence does not lift an explicit hold.

At readiness, Hive Lord grants all compatible releases in parallel. Notify the originating Astra chat and team. Ship automatically on the recorded grant, verify each live result and release its reservation. No background monitoring or new schedules.

## Automation bots

In all existing, resumed, new and remote projects and chats, whenever automation requires a bot, Codex must work with Hive Lord to check for duplicates and build or adapt a bot for that purpose. Define its permissions, scope, tests and handoff. Claude Code Coordinator routes bounded work to Claude. Report results to the originating Codex chat. Keep bots mission-only with no unsolicited work or schedules.

## Browser order

Use this browser order for every browser task across existing, resumed and new chats and projects, including delegated and remote work. If a step is busy, unavailable, unverified or unable to complete the task, move to the next without interrupting active work.

1. Verify the designated default Chrome profile (Default). Never use Profile 2 or Profile 9.
2. Try Codex's cloud browser.
3. Have Grok Bot use its own cloud browser through Web Browser Pilot. If no capable bot exists, Codex and Hive Lord must build or adapt a mission-only bot for this purpose.
4. Have Claude use its own cloud browser.
5. As the final fallback, verify the approved secondary Chrome profile (Profile 11) before use.

Use only these options. Never create profiles or use Guest or Incognito. Keep credentials and session data on their original host. Check whether a previous action succeeded before repeating it. Respect access limits. If all options fail, report the blocker and continue independent work.

## Concurrent deployments by default

Simultaneous deployment is the default for all ready, independent releases across existing, resumed and future projects, chats, missions and tasks, local and remote. No separate concurrency request is needed. This supersedes older serial-by-default rules. Codex coordinates parallel grants with Hive Lord and records each owner, target and revision. Queue only conflicting steps or dependencies, urgent first then ready order. Never preempt active work. Preserve writer locks, explicit holds, review-only scope, mandatory reviews, checks and platform controls. Push to confirmed GitHub, ship each revision once via normal CI, verify each live result separately and report to Astra and the team. Never revive completed or paused work.
