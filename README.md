# claude-issue-triager-action

A GitHub Action that triages a single issue with Claude: sets type / area / readiness /
effort / status labels, surfaces similar issues, posts one structured "gate" comment with
clarifying questions and recommendations, and (opt-in) tidies or rewrites the body and splits
epics into linked sub-issues.

It reads **your** repo's `.github/labels.yml`, `.github/ISSUE_TEMPLATE/`, and `CONTRIBUTING.md`
for vocabulary and conventions, so it adapts to each repo rather than imposing a fixed taxonomy.

## Quick start (in a repo you want to auto-triage)

1. Add a Claude credential as a repo secret: `CLAUDE_CODE_OAUTH_TOKEN` (from `claude setup-token`)
   or `ANTHROPIC_API_KEY`.
2. Copy `examples/labels.yml` → `.github/labels.yml` and customize the `area:*` labels for your repo.
3. Copy `examples/workflows/sync-labels.yml` and `examples/workflows/issue-triager.yml`
   → `.github/workflows/`.
4. (Optional) Copy `examples/CONTRIBUTING.md` and `examples/ISSUE_TEMPLATE/` and tailor them.
5. Push to your default branch. `sync-labels` creates the labels; opening/editing an issue now
   triggers triage.

## Usage

```yaml
- uses: actions/checkout@v5
- uses: jjst/claude-issue-triager-action@v1
  with:
    issue_number: ${{ github.event.issue.number }}
    claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
    # or: anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

## Inputs

| Input                     | Required       | Default             | Notes                                      |
| ------------------------- | -------------- | ------------------- | ------------------------------------------ |
| `issue_number`            | yes            | —                   | Usually `${{ github.event.issue.number }}` |
| `claude_code_oauth_token` | one of the two | `""`                | From `claude setup-token`                  |
| `anthropic_api_key`       | one of the two | `""`                | Console API key                            |
| `model`                   | no             | `claude-opus-4-8`   | Triage-run model                           |
| `max_turns`               | no             | `40`                | Hard ceiling per run                       |
| `profile_url`             | no             | this repo's profile | Footer link in the gate comment            |

## Permissions

The calling job needs `issues: write` and `contents: read` (and `id-token: write` if your
credential flow requires it). See `examples/workflows/issue-triager.yml`.

## How it works

The action bundles `agent/issue-triager.md` and runs it via `anthropics/claude-code-action`. On
each issue event it keeps exactly one "gate" comment (marked `<!-- issue-triager:gate v=1 -->`)
and uses that comment's timestamp to stay idempotent, so the agent's own edits don't loop but
human activity re-triggers it. Ticking the comment's **Improve this issue** box authorizes a full
body rewrite / epic-split pass.
