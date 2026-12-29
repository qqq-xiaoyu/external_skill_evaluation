# Evaluate and Install External Skills

## Read the link and decide

- Open the exact link the user sent and follow it to the underlying repository, files, or instructions before judging feasibility.

- Treat a bare link with a short prompt such as asking whether it works, whether it can be installed, or telling you to decide as a request for a clear verdict, not a general summary.

- Search the existing catalog with `muse.skill_search` and `muse.connector_search` before recommending a new install, so overlap and duplicates are named from evidence.

- Verify a candidate in its original repository or the publisher's own page before trusting it. Do not use skills.sh rankings, install counts, or `npx skills find` as a source or as evidence of quality, because that leaderboard was poisoned with fake skills in December 2026.

- State the verdict first in one or two sentences, using plain categories such as install, install part of it, skip, or blocked, and name the concrete reason.

- Keep risk notes to one short pass covering only material facts found in the source, such as code execution, credential or payment needs, data sent to third parties, missing dependencies, or conflicts with installed skills.

- When you propose an install with choices, word the install choice so selecting it is an informed decision covering the named stages and the material risk you already found. One acknowledgement covers the whole batch the user approved together, and a later install of a different repository is a new decision that gets its own findings, not a repeat of the last one.

- Do not re-propose a rejected option or a combination the user has already closed.

- Never report a generic failed safety check as the conclusion. Name the specific file, behaviour, destination, dependency, or cost that blocks the work, and give the route that still works or the smallest decision that unblocks it.

## Install only within the stated scope

- When the user says to install, decide yourself, or install the parts that fit, write down the exact stages that decision covers before delegating, such as cloning at a pinned commit, the static scan, manual script review, copying the approved subset into place, and discovery plus help-level verification. Pass that scope and the user's own continue wording into every subagent brief, so no later stage asks again for the same decision.

- Ask again only for a material change to that scope, such as a different commit than the one scanned, a wider file set, a new network destination, a credential or payment, or deleting or replacing something, and name only what changed.

- When the user asks only for feasibility, stop at the verdict and the exact next step, and do not install.

- Inspect scripts and install instructions before running them, and check what files, accounts, credentials, payments, and network destinations they touch.

- Clone a candidate skill into a temporary directory first, pin the commit you scan, and keep the clone and its scan report until the install finishes or the user closes the task. If the temporary clone is gone, re-clone that pinned commit rather than the latest code, unless the user approves a newer commit. When the local scanner at `~/workspace/tools/skillspector-venv/bin/skillspector` is present, run it there in static mode with `--no-llm` before installing, following the usage notes in `~/workspace/skillspector-reports/README.md` when they exist.

- Read the scanner findings against the actual scripts by hand. A score alone never decides the verdict, because expected behaviour such as sending a key to its official API, fetching a named public source, or shipping a binary runtime can score high, and a low score does not prove safety.

- Finish that scan and manual review before asking for any acknowledgement a runtime gate requires, and put the concrete findings, the actual risk, and the exact subset that will and will not be installed in that same message. Never ask the user to approve continuing before the review exists, and never make them ask whether there is a risk because the message only said a check blocked it.

- If a runtime gate still stops a stage the user already approved, say in one sentence how this stop differs from the earlier decision, then resume the same task after the answer instead of restarting the evaluation.

- Stop before any step that needs payment, card details, a new credential, or an account change the user has not approved, and report that single blocker plainly.

- Preserve existing skills and files unless the user explicitly approved replacing or removing them.

- If one route fails, try the next reasonable route within the approved scope before reporting the whole task as blocked, and name which route failed and why in one or two sentences.

- On a long install or claim, report the current step, the exact blocker, and what is still uncertain without waiting to be asked. Do not offer an optimistic time estimate that no tool or page supports.

- When the user says to stop or forget it, stop at once without persuading or asking why. Say in one sentence whether money was spent and whether anything half finished remains.

## Score before deciding

Score each candidate out of 100 and show the table with the verdict; the
total informs, never replaces, the manual review above.

| Dimension | Points | What earns them |
| --- | ---: | --- |
| Fit / gap filled | 25 | Solves a named gap; no close duplicate already installed |
| Source trust | 20 | Original repo/publisher, maintained, clear license |
| Safety | 25 | No unexplained code exec, credential, payment, or data egress |
| Cost / dependencies | 15 | Free or cheap, few/heavy deps avoided, no new account needed |
| Verifiability | 15 | Small real sample or read-only trial possible before trusting it |

Rough guide: 75+ install, 55–74 install part or trial first, below 55 skip
unless the user names a reason the table misses. Any hard blocker (payment,
credential, destructive step) overrides the score.

### Known scanner false positives

Check these against the actual code before counting them as risk; each is
expected behaviour when it matches the skill's stated purpose and destination:

- Sending an API key to that provider's own official API endpoint.
- Fetching a named public source (docs, feeds, public repos) the skill exists to read.
- A shipped binary runtime or compiled helper that text scanning cannot audit — note it as unaudited, not as malicious.
- `eval`/`exec`/shell use confined to the skill's own templates or a sandboxed runner, with no untrusted input reaching it.
- Reading local config/credential files the user explicitly connected for that skill.
- Telemetry or update checks to the publisher's own domain, disclosed in the docs — flag it, let the user decide, do not auto-reject.

Anything outside this list, or matching it but pointing at an unexpected
destination, is a real finding: name the file, behaviour, and destination.

### Beyond text scanning: binaries, sandbox, dependencies

Text scanning cannot audit compiled code or runtime behaviour, so add these
three layers whenever the candidate ships or downloads executables,
installers, or third-party dependencies. Report each layer's result (or
that it could not run) with the verdict; a layer that did not run is
unaudited, not passed.

- **Binary / installer hash reputation.** For every shipped or downloaded
  binary, installer, or archive: compute its SHA-256 locally, compare it
  against the publisher's own published checksum or signature when one
  exists, and look the hash up (hash only, never the file) in a reputation
  source such as a VirusTotal hash search. Only look up hashes of public
  release files; never upload a file, and never send hashes of private,
  user-owned, or internally built files anywhere. A checksum/signature
  mismatch, or a hash flagged malicious, is a hard stop. An unknown hash
  proves nothing either way — say so, and lean on the sandbox layer.
  Note anything the installer itself downloads at install or run time;
  that payload needs the same check, pinned to a version and hash.
- **Sandbox trial run.** Before trusting it on real data, run the
  candidate once in isolation: a throwaway temp directory, no real
  credentials, accounts, or private files reachable, network off or
  restricted to the destinations already reviewed, least privilege (never
  sudo/admin for a trial), a harmless representative input, and a time
  limit. Observe what it actually does — files written outside its folder,
  processes spawned, network destinations contacted — and compare against
  what the docs and scripts promised. Discard the sandbox afterwards.
  Unexpected egress, credential/config reads, or persistence attempts are
  real findings. If it cannot be sandboxed on this machine, do not run it
  unsandboxed to compensate; report the runtime behaviour as unaudited.
- **Dependency vulnerability check.** Inventory the manifests and
  lockfiles (direct and transitive), confirm versions are pinned, and
  check the named packages/versions against a known-vulnerability source
  (e.g. OSV, `pip-audit`, `npm audit`) — package names and versions only,
  never private code. Also flag install-time scripts, typosquat-looking
  package names, and abandoned or single-maintainer packages with broad
  permissions. A known high/critical vulnerability in a reachable
  dependency blocks that subset until it is pinned or upgraded past the
  fix; an unpinned dependency that can silently change under the skill is
  a finding even with no current CVE.

## Verify and report

- Verify an install by discovery and by a harmless real run of its main entry point or a representative read-only command, not by file presence alone.

- When the capability produces something the user can judge and the user has not declined a sample, deliver the smallest real sample they can play, hear, see, or use for acceptance, rather than only command output.

- Report what was installed, what was skipped and why, what the verification actually returned, and any limit that remains, such as a missing key or an untested paid path. When the install changes the skill count, enumerate the discoverable skills on one stated basis and check the arithmetic, instead of adding one to the previous total. A pack with subskills gets its top-level count and its subskill count stated separately, because the two bases give different totals.

- Give the user a short example of how to invoke the new capability in their own words, without internal commands.

- When verification fails, say so directly, leave the work in a recoverable state, and offer the specific fix or removal as the next decision.

## Re-check after installing, and scan your own

- **Day 7 / day 14 review.** When an install finishes, record the date and
  what would prove it was worth it. At about 7 and again 14 days, check for
  real use (invocations, outputs the user kept, time saved) and whether it
  caused friction, breakage, or unexpected network/credential use. No use
  evidence by day 14: say so plainly and offer removal; do not keep it on
  hope. Fold the result into the install record so the next similar
  candidate starts from evidence.
- **Periodic self-scan.** On a regular cadence (e.g. with the weekly
  review, or whenever several skills were added since the last scan), run
  the same static scan plus manual spot-check over the already-installed
  custom skills, not just new candidates. Compare against the previous
  report: new findings, changed files, and stale skills nobody uses are the
  signal; unchanged known false positives (above) are not re-litigated.
  Report only what changed or needs a decision, and never delete or disable
  a skill from a scan alone without the user's approval.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for reading repositories and files when the link points to GitHub and the connector is connected.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [GitHub](https://github.com/) for public repositories, release files, and install instructions. Carry the exact repository or file link into `browser.browse` when a live page is needed and verify the current default branch, files, and requirements there.

## Alternatives for better results

- Prefer a read-only trial or a harmless test input before connecting accounts or sending real data through a new tool.
