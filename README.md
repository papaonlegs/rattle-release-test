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

## A draft release and its target

Also for openrattleorg/rattle#1491. [`draft-target-check.yml`](.github/workflows/draft-target-check.yml) has a job token that may only write contents. It was started by hand on an annotated and on a lightweight tag (2026-12-23): [51431014607](https://github.com/papaonlegs/rattle-release-test/actions/runs/51431014607), [51431020904](https://github.com/papaonlegs/rattle-release-test/actions/runs/51431020904). Both show that `gh release create --draft --verify-tag --target <commit>` makes the draft, and that the list of releases holds a draft for a token that may write. One of the two tags was then deleted and its draft published: the tag came back at the draft's target, while `main` was one commit ahead. The test releases and tags were deleted afterwards.

## The example release workflow for apps

For [openrattleorg/rattle#1433](https://github.com/openrattleorg/rattle/issues/1433). [`release.yml`](.github/workflows/release.yml) is `stack/app/release.yml` of openrattleorg/rattle, copied as its header says, with the two things it asks to change: the Build step, here a C program ([`hello.c`](hello.c)) as a stand-in for an app's build, and `FILES`, here the program and a tar of it. Three tags were pushed (2026-12-23):

| Tag | What happened | Run |
| --- | --- | --- |
| `v1.0.0`, on `main` | It built, wrote `SHA256SUMS`, made a draft, downloaded the draft's files and checked them, and published. [The release](https://github.com/papaonlegs/rattle-release-test/releases/tag/v1.0.0) holds `hello`, `hello-linux-x86_64.tar.gz` and `SHA256SUMS`. Downloaded with `curl` and no token, `sha256sum --check --strict SHA256SUMS` passes and the program runs. | [51439945138](https://github.com/papaonlegs/rattle-release-test/actions/runs/51439945138) |
| `v1.0.1`, on the branch `not-built`, where `FILES` also names a file that the build does not write | It stopped at "Write SHA256SUMS": `dist/not-built.tar.gz was not built: it is missing or empty`. No release was made, not even a draft. | [51440195899](https://github.com/papaonlegs/rattle-release-test/actions/runs/51440195899) |
| `v1.0.2`, on the branch `asset-dropped`, where one added step deletes a file from the draft, as after an upload that went wrong | It stopped at "Check the release": `the release does not hold the files that were built`. "Publish the release" did not run, and the release stayed a draft. The draft was deleted by hand afterwards. | [51440213930](https://github.com/papaonlegs/rattle-release-test/actions/runs/51440213930) |

## Taking an artifact from a particular build job

For [openrattleorg/rattle#1491](https://github.com/openrattleorg/rattle/pull/1491), tested on 2026-12-23 at [d42137f](https://github.com/papaonlegs/rattle-release-test/commit/d42137f96834c360372e5c8883dc1e840c84bb9d). [bootstrap.yml](.github/workflows/bootstrap.yml) uploads a few words in a file called `rattle`. [take-compiler.yml](.github/workflows/take-compiler.yml) tries the download step with read-only permissions. The test compares the file byte for byte and never runs it.

| Build | Result |
| --- | --- |
| [Original upload](https://github.com/papaonlegs/rattle-release-test/actions/runs/51453197480) | The [download](https://github.com/papaonlegs/rattle-release-test/actions/runs/51453264911) accepted artifact `17712034441`. Its zip matched the SHA-256 in the build job's step name and the file matched the original text. |
| [A second job replaces the upload](https://github.com/papaonlegs/rattle-release-test/actions/runs/51453332840/attempts/1) | The name stayed the same. The build recorded `17711559232` and the later upload got `17712239282`. The [check](https://github.com/papaonlegs/rattle-release-test/actions/runs/51453400129) required the ID mismatch message and verified that no file was installed. |
| [Full re-run of the second build](https://github.com/papaonlegs/rattle-release-test/actions/runs/51453332840/attempts/2) | GitHub reported attempt 2 and the new replacement had ID `17713423473`. The [next download](https://github.com/papaonlegs/rattle-release-test/actions/runs/51453563709) skipped that run and accepted the original file from the earlier build. |

## Checking both downloads of a release package

[This three-job run](https://github.com/papaonlegs/rattle-release-test/actions/runs/51456376236) exercised [transfer.yml](.github/workflows/transfer.yml) on 2026-12-23. The first job uploaded a text package and checksum as artifact `17714307515` and an unrelated file as artifact `17714678094`. Both download logs show that the action selected only `17714307515`, with the same expected SHA-256. The two fresh runners checked the exact file list, text and checksum. The last job also checked the compiler and trial digests passed as job outputs. The files were plain text throughout. No signing key, environment or release was involved.
