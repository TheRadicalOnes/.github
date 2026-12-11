# .github

Organization-wide defaults for TheRadicalOnes. GitHub uses these in any repo that doesn't have its own version.

| File | What it does |
|---|---|
| [`.github/pull_request_template.md`](.github/pull_request_template.md) | Default PR template |
| [`.github/workflows/pr-template.yml`](.github/workflows/pr-template.yml) | Reusable workflow that adds the PR template to PRs opened outside the website (Gearset, CLI, IDEs) |
| [`.github/workflows/request-review-slack.yml`](.github/workflows/request-review-slack.yml) | Reusable workflow that posts a PR to Slack when it has the `needs review` label and isn't a draft |
| [`.github/workflows/ai-review.yml`](.github/workflows/ai-review.yml) | Reusable workflow that asks Claude to review a PR when someone comments `/code-review` on it |
| [`ai-review/instructions.md`](ai-review/instructions.md) | The team's review rules, which Claude follows in every AI code review |
| [`.github/workflows/ai-review-learn.yml`](.github/workflows/ai-review-learn.yml) | Opens a pull request each night with new review rules taken from people's comments on merged PRs |
| [`ai-review/rejected.md`](ai-review/rejected.md) | Rules a person turned down, which the learning workflow never proposes again |
| [`templates/CLAUDE.md`](templates/CLAUDE.md) | A `CLAUDE.md` for Salesforce repos, with a short version of the team's coding standards for AI coding agents |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Default contributing guide: PR conventions, and where to find each project's branch and release rules |

Edit a file here and it changes for every repo that uses the default.

Project-specific rules (branching, release strategy) belong in that repo's own `CONTRIBUTING.md`, which overrides the default.

## Adding the PR template workflow to a repo

GitHub only pre-fills the template on the website. To also cover PRs opened from Gearset, the CLI or an IDE, add this file to the repo as `.github/workflows/pr-template.yml`:

```yaml
name: PR template

on:
  pull_request:
    types: [opened]

jobs:
  fill:
    uses: TheRadicalOnes/.github/.github/workflows/pr-template.yml@main
    permissions:
      pull-requests: write
```

It skips Gearset promotion PRs (`gs-pipeline/*`), bots, PRs that already have the template, and any PR whose description contains `<!-- skip-pr-template -->`.

## Adding the Slack review-request workflow to a repo

To post a repo's PRs to Slack when they need a review, add this file to the repo as `.github/workflows/request-review-slack.yml`:

```yaml
name: Request review in Slack

on:
  pull_request:
    types: [labeled, ready_for_review]

jobs:
  notify:
    uses: TheRadicalOnes/.github/.github/workflows/request-review-slack.yml@main
    secrets: inherit
```

It posts when the `needs review` label is added to a non-draft PR, or when a draft that already has the label is marked "Ready for review". Drafts are never posted.

The repo needs a `needs review` label, and the file has to be on every branch that PRs target (`main`, `development`, etc.): the workflow only runs for PRs whose target branch contains it. The Slack webhook comes from the org secret `SLACK_WEBHOOK_URL`.

## Adding the AI code review workflow to a repo

To let people ask Claude for a review on a repo's PRs, add this file to the repo's default branch as `.github/workflows/ai-review.yml`:

```yaml
name: AI code review

on:
  issue_comment:
    types: [created]
  # Adds a "Run workflow" button on this workflow's page in the Actions tab.
  workflow_dispatch:
    inputs:
      branch:
        description: Branch or pull request number to review (it needs an open pull request)
        required: true
        type: string

jobs:
  review:
    uses: TheRadicalOnes/.github/.github/workflows/ai-review.yml@main
    with:
      # Empty unless an admin sets these variables for the org or this repo.
      model: ${{ vars.AI_REVIEW_MODEL }}
      effort: ${{ vars.AI_REVIEW_EFFORT }}
      target: ${{ inputs.branch }}
    permissions:
      contents: read
      pull-requests: write
      id-token: write
    # Pass only what the review needs to sign in, not every secret in the repo.
    # A subscription token, when there is one, is used instead of the API key.
    secrets:
      ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
```

To start a review, comment `/code-review` on the PR. An eyes reaction on the comment shows that the review started. Claude posts a comment on each line with a problem, and the workflow then posts one summary comment that names the model. Claude gets no shell: it can only read the PR and the code and leave line comments, so it can't approve, block or push. Only people with write access to the repo can start a review, and a new `/code-review` while one is running cancels the old run. A later review of the same PR does not repeat a comment that is already on a line, from an earlier review or from a person: it only comments on problems that have no comment yet, and its summary marks the others as raised before. It also hides the summaries of earlier reviews as outdated, so only the latest summary is open. A review of a PR from a fork stops with a message before any of the fork's code is downloaded.

You can also start a review from the repo's Actions tab: open **AI code review**, click **Run workflow**, leave "Use workflow from" on the default branch and type the branch or PR number to review. The branch needs an open PR. A run started this way can't post comments on lines, so the summary lists each problem with its file and line, and the review also shows on the run's page.

Claude follows the team's review rules in [`ai-review/instructions.md`](ai-review/instructions.md) in every repo. A broken "must" rule is posted on its line like any other problem, and broken "should" rules are listed as suggestions in the summary. Every finding starts with a badge that shows how serious it is, which is Critical, High, Medium or Low, and the Severity section of the rules says when each level applies. The badges are images from shields.io, so a finding shows the level as a plain word when that site cannot be reached. On a pull request that changes 400 or more lines of code, the summary can also end with one idea, which is a change that no rule asks for but that would make the code easier to read or maintain. An idea has an Idea badge and no level. A second pass writes it at `xhigh` effort, whatever effort the review itself uses, so the summary of a larger pull request takes a few minutes longer. Metadata, data and text files are not counted in those 400 lines. To change a rule, open a PR on that file, and every repo uses the new version from its next review. The workflow reads the file from this repo and never from the PR under review, so a PR can't change the rules of its own review. A repo's root `CLAUDE.md` on its default branch can add rules for that repo, and it wins where the two differ.

The model is `claude-opus-5-5` unless the `AI_REVIEW_MODEL` variable is set for the org or the repo, and the repo's value wins. The effort is `medium` unless the `AI_REVIEW_EFFORT` variable is set the same way, to `low`, `medium`, `high`, `xhigh` or `max`. Higher effort finds more but costs more per review, and any other value stops the run with an error. To change the defaults for every repo, edit `MODEL` and `EFFORT` in the reusable workflow.

The repo needs the [Claude GitHub App](https://github.com/apps/claude) installed and one of two secrets for Claude to sign in with:

- `ANTHROPIC_API_KEY`, an API key from the Claude Console. Each review is billed to the Console account.
- `CLAUDE_CODE_OAUTH_TOKEN`, a token made with `claude setup-token` by someone with a Claude subscription. Reviews then count against that person's subscription limits, which they share with their own Claude use, and stop for every repo if the token expires (after a year) or the person's plan changes. Claude Code's docs recommend an API key for secrets shared across repos.

When both reach the workflow, the subscription token is used, and the run log says which one signed in. GitHub runs comment workflows from the default branch only, and the Run workflow button uses the default branch's copy too, so the file doesn't have to be on any other branch.

## Learning review rules from merged pull requests

[`.github/workflows/ai-review-learn.yml`](.github/workflows/ai-review-learn.yml) runs every night in this repo. No other repo needs a file for it.

1. It lists the pull requests merged across the org since its last nightly run and keeps those with comments from org members or collaborators. Bots, outsiders and commands such as `/code-review` do not count, and the author's own comments do.
2. Claude decides on every comment, resolved and outdated ones included. Each kept comment names the rule it added or changed, and each comment skipped as already covered quotes the rule that covers it. The run fails when a comment has no decision or a named rule is not in the file. It turns the comments that teach a general practice into rules. It skips comments about a client's business rules. A rule the review already has gets rewritten when a comment sharpens it, or when the review missed it on that pull request.
3. The rules go into [`ai-review/instructions.md`](ai-review/instructions.md) and the shared block of [`templates/CLAUDE.md`](templates/CLAUDE.md), in one open pull request from the `ai-review-learn` branch. Later runs add to that pull request until it is merged.
4. Each run that adds rules posts to Slack with the comments each rule came from and the decision on every comment. The pull request names no client, because this repo is public, and the run stops if a rule names one of the org's repos or a file the comments were on.

To turn a rule down, move it to [`ai-review/rejected.md`](ai-review/rejected.md) on the pull request's branch. The learning step never proposes a rule listed there.

To learn from one pull request, open **Learn review rules from merged pull requests** in the Actions tab, click **Run workflow** and type the pull request as `AMIA#70`. It can be open or merged. **Notify** chooses where Slack hears about it: `dm` for testing, `channel` for #consulting-dev.

It needs this setup once, at the org level:

- A GitHub App installed on all repos with read and write access to contents and pull requests. Each run asks for a read-only token for all repos and a write token for this repo only. Its client ID goes in the variable `REVIEW_LEARNER_CLIENT_ID` and its private key in the secret `REVIEW_LEARNER_PRIVATE_KEY`.
- `SLACK_LEARN_WEBHOOK_URL`, a webhook that posts to #consulting-dev, and `SLACK_DM_WEBHOOK_URL`, a webhook that posts to one person for test runs.
- `CLAUDE_CODE_OAUTH_TOKEN` or `ANTHROPIC_API_KEY`, as for the AI code review.

## Adding the CLAUDE.md briefing to a repo

Claude Code and other AI coding agents read the `CLAUDE.md` at the root of a repo before they write code. [`templates/CLAUDE.md`](templates/CLAUDE.md) gives them a short version of the team's coding standards, so the code follows the review rules from the start. It is for Salesforce repos.

- In a repo with no `CLAUDE.md`, copy the template to the root of the repo and fill in the "This repo" section.
- In a repo that already has one, copy only the block between the `team-standards:start` and `team-standards:end` lines to the end of the file. Above the block, add a line that says the rest of the file wins where it differs from the team standards.

Keep the two marker lines. They show where the shared block is, so a newer version of the template can replace it without touching the rest of the file. Put anything specific to the repo outside the block, such as a client prefix used in place of `R1_`. The AI review lets the rest of a repo's `CLAUDE.md` change the shared rules for that repo, and it treats the block as a copy that changes nothing.
