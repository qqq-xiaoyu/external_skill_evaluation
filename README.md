# external_skill_evaluation

Evaluate a skill, tool, or repository from a shared link, then install and
verify only the parts that fit — with the user's approval.

This is an agent skill (`SKILL.md` + `skill.yaml`) that grew out of repeated
real-world requests of the form "here's a link, is it any good, install it if
it fits". It encodes the workflow that kept those requests from stalling:

- **Verdict first.** Open the exact link, follow it to the underlying
  repository, and answer in plain categories: install, install part of it,
  skip, or blocked — with the concrete reason.
- **Check overlap before recommending.** Search the existing skill and
  connector catalog first, so duplicates are named from evidence.
- **Verify at the source.** Trust the original repository or the publisher's
  own page, not leaderboards or install counts.
- **Review before installing.** Clone into a temporary directory, pin the
  commit, run a static scan when available, and read the scripts by hand.
  A scanner score alone never decides.
- **One decision covers the batch.** A single informed approval covers the
  named stages (clone, scan, review, copy the approved subset, verify);
  ask again only when the scope materially changes.
- **Stop at money and credentials.** Payment, card details, new credentials,
  or account changes always need explicit approval first.
- **Verify with a real run.** Discovery plus a harmless real invocation or a
  small acceptance sample, not file presence alone.
- **Report honestly.** What was installed, what was skipped and why, what
  verification actually returned, and what remains untested.
- **Score it.** A 100-point table (fit, source trust, safety, cost,
  verifiability) shown with the verdict; hard blockers override the score.
- **Know the false positives.** A short list of expected scanner hits
  (key to its own official API, named public fetches, binary runtimes…)
  checked against the code instead of re-litigated every scan.
- **Re-check after installing.** Day 7 and day 14 reviews for real use;
  no evidence by day 14 means offer removal.
- **Scan your own, periodically.** The same scan over already-installed
  custom skills, diffed against the last report; only changes and
  decisions get reported.
- **Beyond text scanning.** When a candidate ships binaries, installers,
  or dependencies: local SHA-256 checked against the publisher's
  checksum/signature plus a hash-only reputation lookup (public release
  files only — files are never uploaded, and hashes of private files are
  never sent anywhere), an isolated sandbox trial run with no real
  credentials or private data, and a dependency vulnerability check over
  pinned direct and transitive versions. A layer that could not run is
  reported as unaudited, not passed.

## Usage

Copy this folder into your agent's custom-skills directory, or point your
agent at `SKILL.md`. The skill references Muse-specific tools
(`muse.skill_search`, `muse.connector_search`) and a local SkillSpector
setup; adapt those names to your own environment — the workflow itself is
tool-agnostic.

## Files

- `SKILL.md` — the skill instructions.
- `skill.yaml` — name, description, and revision history.
