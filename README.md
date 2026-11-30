# PR Flow

**Stop babysitting pull requests.** PR Flow takes your agent from "it's done" to "it's merged". It opens the PR, sits through CI and every reviewer bot, fixes or answers each finding, and merges only when you've said so and the checks are clean.

Got a backlog? `pr sweep` works through every open PR in a repo in one go and hands you back a single table.

**PR Flow** is the MIT-licensed agent plugin for that lifecycle, maintained by Wicked Sick Ltd. The rules live in [landing-prs](skills/landing-prs/SKILL.md). The command form is [pr](skills/pr/SKILL.md). The wait step is [pr-wait.sh](skills/landing-prs/pr-wait.sh). Merge bookkeeping lives in [merge-attribution](skills/merge-attribution/SKILL.md) and [tests-ci-only-self-merge](skills/tests-ci-only-self-merge/SKILL.md) (a narrow standing permission, only where the owner recorded it). Current release: **1.1.5**.

This repository is the source of truth. Marketplace copies, including `Wicked-Sick-Ltd/ai-marketplace`, vendor from here. See [VENDORED.md](VENDORED.md).

## Verbs

Ask the agent to run the [pr](skills/pr/SKILL.md) skill. The first word is the verb.

| Verb | What it does |
| --- | --- |
| `create` | If you are on `main`, `master` or `develop`, branch first. Commit, push, and open the pull request, then watch. A finished pull request is marked ready for review. Draft is only for work still in progress. |
| `watch` | Run `pr-wait.sh` until every check and commit status on the head commit has finished and passed, and no review thread is still open. Fix or answer each finding. This verb does not merge. |
| `merge` | Merge only after that clean watch, and only when you have said to. The digest must show `checks_pending=0`, `checks_failed=0`, `unresolved_threads=0`, `truncated=0`, and `head=` must be the commit that merges. |
| `land` | `create`, then `merge`. Asking to land, ship or merge authorises that pull request, unless the change is sensitive and the request did not cover it. |
| `status` | Print one digest with `--no-wait`. Report whether it merged, the check state, and any open threads. |
| `sweep` | List every open pull request, run status on each, watch any with findings, and merge only the ones you said to merge. Hand back one table. |

## Sweep

`pr sweep` is that last verb. It is not a separate program. Ask the agent:

> pr sweep

Name the repository when it is not the current one (`--repo OWNER/NAME`). Repeat that flag for each repository you name.

`gh pr list` returns at most 30 pull requests unless `--limit` is higher, so that command is not the list. The agent lists every open pull request with:

```bash
gh api --paginate --method GET "repos/OWNER/NAME/pulls?state=open&per_page=100" --jq '.[] | {number,title,headRefName:.head.ref,isDraft:.draft}'
```

`--paginate` follows `Link` until the last page. A page of 100 is not the end. If the command fails, sweep stops and does not continue from a partial list. For each open pull request the agent then:

1. Runs `status` (one digest, no waiting).
2. Runs `watch` when that digest has findings.
3. Runs `merge` only for a pull request you said to merge.
4. Runs `gh pr ready` when the work is finished and the pull request is still a draft, then watches again.

You get one table back: pull request, state, failures, open threads, action taken.

Sweep does not open a new pull request. It does not merge one you did not ask it to merge.

## Safe by default

- Installing the plugin is not permission to merge.
- Changes to auth, payments, migrations, infra or secrets stop and ask you first, unless your request covered that risk.
- It never uses `--admin`.
- Every merge leaves an attribution comment on the pull request.

A repository label is not permission either. If the agent cannot tell whether you authorised the merge, it asks. The comment is required by [merge-attribution](skills/merge-attribution/SKILL.md). `pr-wait.sh` does not post it. [merge-audit.sh](skills/merge-attribution/merge-audit.sh) lists merges that have none.

## Quick start

Ask the agent:

> Land this. Open the pull request, wait for CI and the reviewer bots, fix what they find, and merge when the digest is clean.

That request is what authorises the merge. The agent still asks when the change touches auth, payments, migrations, infra, or secrets and this request did not cover that risk.

The agent follows [landing-prs](skills/landing-prs/SKILL.md). To print one digest for pull request 42 without waiting:

```bash
bash skills/landing-prs/pr-wait.sh 42 --repo OWNER/NAME --no-wait
```

Exit 0 means every listed check on that commit passed. Pass the SUMMARY `head=` value to `gh pr merge --match-head-commit`. To print settings with no GitHub call:

```bash
bash skills/landing-prs/pr-wait.sh --dry-run
```

## Install for Cursor

The tree is a Cursor plugin (`.cursor-plugin/plugin.json`) and a portable Agent Plugin (`plugin.json` at the root).

**On your machine.** Clone this repository and copy it to `~/.cursor/plugins/local/pr-flow` (the copy must live inside that folder). Reload Cursor, then open **Customize** and confirm `landing-prs` and `pr`. Enterprise admins must allow local plugin imports.

**For a team.** In the Cursor dashboard, open **Plugins & MCPs**, add a team marketplace with **Import from Repo**, and paste:

`https://github.com/Wicked-Sick-Ltd/pr-flow`

Add the `pr-flow` plugin and set who can install it. The Cursor GitHub App needs access to this repository. Turn on **Auto Refresh** so pushes here update the marketplace index.

**Cursor Marketplace.** After this repository is public, submit it at [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish). Listed plugins are open source, and this package is MIT.

Start a new agent session after installing so the skills load.

## Who merged what

Every merge an agent makes leaves one comment on the pull request ([merge-attribution](skills/merge-attribution/SKILL.md)). GitHub is the merge log, so nothing else is written down. To list a day's merges across one or more GitHub users or organisations, with the merges that have no attribution comment first:

```bash
bash skills/merge-attribution/merge-audit.sh --owner OWNER --date 2026-11-27
```

Exit 0 means every merge that day carries an attribution comment. Exit 1 means at least one does not, or has too many comments to check. Exit 3 means the list could not be completed. A comment counts only when it was posted at or after the merge by the account that merged, or by an owner, member or collaborator of the repository. `--dry-run` prints the search with no GitHub call.

## Requirements

- [GitHub CLI](https://cli.github.com/) (`gh`), authenticated for the repositories you land
- Bash
- [`jq`](https://jqlang.org/)

On Windows, use Git Bash or WSL with those tools on `PATH`. Resolve `pr-wait.sh` and `merge-audit.sh` from the installed skill folders (`skills/landing-prs/` and `skills/merge-attribution/` beside this plugin).

## Fetch pr-wait.sh

Fetch the helper from this repository: `Wicked-Sick-Ltd/pr-flow`, path `skills/landing-prs/pr-wait.sh`. The old location `Wicked-Sick-Ltd/ai-grok-repo` `plugins/pr-flow/skills/landing-prs/pr-wait.sh` returns 404.

Run the `pr-wait.sh` that shipped with the skill. Do not replace that copy with a download. A machine that does not already have the skill can fetch one pinned revision. Set `ref` to the commit or tag, and `want` to the blob sha of `pr-wait.sh` at that ref.

```bash
ref="<commit-or-tag>"
want="<blob sha of pr-wait.sh at that ref>"
dest="$(mktemp)"
meta="$(mktemp)"
(set -o pipefail; gh api --method GET -f ref="$ref" repos/Wicked-Sick-Ltd/pr-flow/contents/skills/landing-prs/pr-wait.sh > "$meta") && test "$(jq -r .sha < "$meta")" = "$want" && jq -r .content < "$meta" | base64 -d > "$dest" && chmod +x "$dest"
```

Run `"$dest"`. `--method GET` is required: `gh api` sends a POST when `-f` is present, and the contents API does not return the file for that POST. `mktemp` creates a new private file, so the helper is not written to the fixed path `/tmp/pr-wait.sh`. On a shared machine another user can replace that fixed path before it is executed. `pipefail` makes a failed `gh api` fail the command. Without it, `base64 -d` can succeed on empty input and leave an empty executable. The sha check refuses the file when the blob is not the revision named in `want`.

## Cloud agent environment

Cursor Cloud Agents run `bash .cursor/install.sh` from `.cursor/environment.json`. The script is idempotent and does not call GitHub. It installs `gh`, `jq`, Python 3, and `column` (`bsdextrautils`) for the helper and the regression tests, plus `shellcheck`, `shfmt`, and `bats` for shell checks. When `GH_TOKEN` and `GITHUB_TOKEN` are both unset, it prints a warning that names those variables and still exits 0. The regression tests mock `gh` and stay offline.

## Other agents

Claude, Codex, and Copilot manifests live in `.claude-plugin/`, `.codex-plugin/`, and the root `plugin.json`. Point those marketplaces at this repository.

## Privacy and terms

PR Flow is skills plus a local Bash, `gh` and `jq` helper. It sends no data anywhere except to GitHub, through the `gh` login already on your machine, and it collects nothing.

The publisher is [Wicked Sick Ltd](https://wickedsick.com). The licence is [MIT](LICENSE).

## License

[MIT](LICENSE). Copyright Wicked Sick Ltd.

Changes: [CONTRIBUTING.md](CONTRIBUTING.md). Security reports: [SECURITY.md](SECURITY.md).
