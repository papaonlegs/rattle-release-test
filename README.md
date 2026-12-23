# rattle-release-test

Test runs for [Open Rattle](https://github.com/openrattleorg/rattle). Nothing here is a real release, and this repository holds no secret.

## What the limits of a GitHub environment do

For [openrattleorg/rattle#1491](https://github.com/openrattleorg/rattle/pull/1491), whose release workflow signs with a key kept in a GitHub environment.

The environment `release` of this repository has the two limits that pull request asks for: only tags `v*` may use it, and a run needs a reviewer's approval. It holds no secret. [`environment-check.yml`](.github/workflows/environment-check.yml) has one job that names the environment and one step that prints the ref. It was started by hand on five refs (2026-12-23):

| Started on | What happened | Run |
| --- | --- | --- |
| the branch `main` | refused in 2 seconds, no step ran: `Branch "main" is not allowed to deploy to release due to environment protection rules.` | [51339423993](https://github.com/papaonlegs/rattle-release-test/actions/runs/51339423993) |
| the branch `changed-workflow`, where the workflow file is changed | refused the same way, no step ran | [51339475729](https://github.com/papaonlegs/rattle-release-test/actions/runs/51339475729) |
| the tag `test-1` | refused, no step ran: `Tag "test-1" is not allowed to deploy to release due to environment protection rules.` | [51339717270](https://github.com/papaonlegs/rattle-release-test/actions/runs/51339717270) |
| the tag `v0.0.1`, on a commit of `main` | waited for approval with no step run; its step ran only after the approval | [51339300702](https://github.com/papaonlegs/rattle-release-test/actions/runs/51339300702) |
| the tag `v0.0.2`, on the changed commit, which is not on `main` | passed the tag limit and waited for approval with no step run; cancelled, never approved | [51339695636](https://github.com/papaonlegs/rattle-release-test/actions/runs/51339695636) |

So the tag limit stops every run on a branch, a changed workflow file included, and the approval is what decides a run on a tag: a tag `v*` can sit on any commit.

The saved limits can be read by anyone:

```sh
gh api repos/papaonlegs/rattle-release-test/environments/release
gh api repos/papaonlegs/rattle-release-test/environments/release/deployment-branch-policies
```

The workflow `draft-target-check` shows what a draft made with `--target` does when its tag is deleted before it is published.
