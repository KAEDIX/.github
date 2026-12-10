**TL;DR** :: <one plain sentence: what this PR changes>

<!-- land.sh and slice_pr.sh write this body themselves; a PR opened by hand fills it in, or runs
     `tools/merge/pr_body.py --pr <n> --repo <owner/name>` from kdx-devpanel. standard-check (PR) fails a PR
     without the five parts, a title ending in its issue's (#n), and a proof line (kdx-devpanel issue 557). The
     closing line says `Closes #<issue>` when the issue can close at the merge, and `Refs #<issue>` when it has an
     `(after merge)` item or the PR changes a screen (kdx-devpanel issue 744). -->
<!-- land:summary -->
### Why
#<issue>, <its title>: <why it matters>

### What changed
- <each change>

### Done when
- D1: <each item of the issue's Done when list, and whether this PR builds it>

### Not built
- <anything the issue asks for that this PR leaves out, with its follow-up; delete this part if none>

### Proof
<replace this line: a proof code block if it changes what is on screen, else one line: Proof: not-visual <why>>

Closes #<issue>
<!-- /land:summary -->

Issue: #<issue>
