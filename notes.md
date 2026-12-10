### Part 0: Set the Scene

```console
$ ./setup.sh

Done. Repository: /home/dev-delorian/Projects/ironhack-devops-lab-conventional-commits/sandbox/clippy
Tag v1.2.0 is the last release; commits after it are unreleased.
601c775 (HEAD -> main) fix stuff
65ec9e1 feat(stats)!: rename fields in /stats response
d0eabd5 chore(deps): bump fastapi
0a7feca wip
37dbc4f docs: update README
39ab6f6 fix(redirect): return 404 for unknown code
b5ed46c fix: handle empty url
0d2ba79 feat(api): add custom aliases
```

### Part 1: Recon: Read the History
```console
$ cd sandbox/clippy
git log --oneline v1.2.0..HEAD
git tag -n
cd ../..
601c775 (HEAD -> main) fix stuff
65ec9e1 feat(stats)!: rename fields in /stats response
d0eabd5 chore(deps): bump fastapi
0a7feca wip
37dbc4f docs: update README
39ab6f6 fix(redirect): return 404 for unknown code
b5ed46c fix: handle empty url
0d2ba79 feat(api): add custom aliases
v1.0.0          1.0.0
v1.2.0          1.2.0
```

#### Q1: Conventional Commit Format

Six of the eight unreleased commits follow the Conventional Commits format. 
The two invalid commit messages are `wip` and `fix` stuff. 
They lack the required structure and do not clearly describe the changes.

#### Q2: Classify Each Commit

| Commit | Change type | Would a customer notice it? |
|---|---|---|
| `fix stuff` | Unknown | Unknown |
| `feat(stats)!: rename fields in /stats response` | Breaking change | Yes |
| `chore(deps): bump fastapi` | Dependency update | Usually not |
| `wip` | Work in progress | Unknown |
| `docs: update README` | Documentation | Possibly |
| `fix(redirect): return 404 for unknown code` | Bug fix | Yes, when using an unknown code |
| `fix: handle empty url` | Bug fix | Yes, when submitting an empty URL |
| `feat(api): add custom aliases` | New feature | Yes |

#### Q3: Breaking Change

The commit `feat(stats)!: rename fields in /stats response` introduces a breaking change. 
The exclamation mark indicates that backward compatibility is broken. Existing API clients may stop working because they expect the original response field names.

#### Q4: Semantic Versioning

- `feat` increases the MINOR version because it introduces backward-compatible functionality.
- `fix` increases the PATCH version because it introduces a backward-compatible bug fix.
- `!` increases the MAJOR version because it indicates a breaking change.

#### Prediction: Next Release

2.0.0 - Major Release

The next release should be version 2.0.0 because the unreleased commits include a breaking change. 
Breaking changes take precedence over new features and bug fixes when determining the next version.

### Part 2: Switch on the Gatekeeper: `commit-msg` Hook

```console
$ echo "fixed stuff" > /tmp/m && hooks/commit-msg /tmp/m; echo "exit code: $?"
Commit message rejected.
  expected: type(scope): subject   for example: fix(api): handle empty url
  types:    feat fix docs style refactor perf test build ci chore revert
  got:      fixed stuff
exit code: 1
```

```
$ echo "fix(api): handle empty url" > /tmp/m && hooks/commit-msg /tmp/m; echo "exit code: $?"
exit code: 0
```

```console
$ echo "Feat: capital" > /tmp/m && hooks/commit-msg /tmp/m; echo "exit code: $?"
Commit message rejected.
  expected: type(scope): subject   for example: fix(api): handle empty url
  types:    feat fix docs style refactor perf test build ci chore revert
  got:      Feat: capital
exit code: 1
```

```console
$ echo "feat:no space" > /tmp/m && hooks/commit-msg /tmp/m; echo "exit code: $?"
Commit message rejected.
  expected: type(scope): subject   for example: fix(api): handle empty url
  types:    feat fix docs style refactor perf test build ci chore revert
  got:      feat:no space
exit code: 1
```

```console
$ echo "docs: fix typo" > /tmp/m && hooks/commit-msg /tmp/m; echo "exit code: $?"
exit code: 0
```

```console
$ echo "fix(): empty scope" > /tmp/m && hooks/commit-msg /tmp/m; echo "exit code: $?"
Commit message rejected.
  expected: type(scope): subject   for example: fix(api): handle empty url
  types:    feat fix docs style refactor perf test build ci chore revert
  got:      fix(): empty scope
exit code: 1
```

#### Activate the Hook

```console
$ git -C sandbox/clippy config core.hooksPath "$PWD/hooks"
```

```console
$ cat sandbox/clippy/.git/config
[core]
        repositoryformatversion = 0
        filemode = true
        bare = false
        logallrefupdates = true
        hooksPath = /home/dev-delorian/Projects/ironhack-devops-lab-conventional-commits/hooks
[user]
        name = Clippy Team
        email = team@clippy.dev
[commit]
        gpgsign = false
```

#### Test the Hook with Git

The `--allow-empty` option allows us commit without changes.

```console
$ git -C sandbox/clippy commit --allow-empty -m "fixed stuff"
Commit message rejected.
  expected: type(scope): subject   for example: fix(api): handle empty url
  types:    feat fix docs style refactor perf test build ci chore revert
  got:      fixed stuff
```

```console
$ git -C sandbox/clippy commit --allow-empty -m "chore: try the hook"
[main 5eb77ac] chore: try the hook
```

#### Answer the Questions

##### Q1: Is the error message clear enough for a tired colleague at 18:00?

Yes, the error message is clear enough. 
It shows the expected format, provides a valid example, 
lists the allowed commit types, and displays the rejected message.

##### Q2: A hook lives on one machine. How would a whole team get the same hook, and what would still let someone skip it?

The team can store the hook in a version-controlled directory 
and configure `core.hooksPath` on each developer's machine.

```console
$ git commit --no-verify -m "fixed stuff"
```

However, developers can bypass the commit-msg hook using `--no-verify`. 
To enforce the rules across the entire team, commit messages should also be validated in the CI pipeline.

### Part 3: Release Notes Without a Human

```console
$ ./changelog.sh
## Changes since v1.2.0

### BREAKING CHANGES
- rename fields in /stats response

### Features
- add custom aliases

### Bug Fixes
- return 404 for unknown code
- handle empty url
```

Q: Which two commits would be lost from the release notes 
even though they may be real changes, 
and what does that tell you about writing good messages?

The commits `wip` and `fix stuff` are missing from the release notes 
because they do not follow the Conventional Commits format. 
This demonstrates why clear and properly structured commit messages are important for automated release note generation.

Update the `changelog.sh`.

```console
$ ./changelog.sh
## Changes since v1.2.0

### BREAKING CHANGES
- rename fields in /stats response

### Features
- add custom aliases

### Bug Fixes
- return 404 for unknown code
- handle empty url

### Documentation
- update README
```

Predict: Would a commit `docs(api): fix a typo` appear under Documentation? And `Docs: fix a typo`?

- `docs(api): fix a typo`: yes
- `Docs: fix a typo`: no

#### The Version Number Is a Function

```console
$ ./next-version.sh
2.0.0
```

#### Think

Was your prediction right? Why does the breaking rule come before the feature rule?

- Correct

- The breaking change rule comes before the feature rule 
because breaking changes have the highest priority in Semantic Versioning. 
Otherwise, a breaking feature could incorrectly trigger 
a MINOR version increment instead of a MAJOR one.

```console
$ git -C sandbox/clippy tag -a v2.0.0 -m "Release 2.0.0"
```

```console
$ git -C sandbox/clippy tag -n
v1.0.0          1.0.0
v1.2.0          1.2.0
v2.0.0          Release 2.0.0
```

```console
$ ./changelog.sh
./next-version.sh
## Changes since v2.0.0

2.0.0
```

### Part 5: Clean up the history without losing anyone's work

#### Create a branch and inspect commits

```console
$ cd sandbox/clippy
$ git switch -c cleaned main
Switched to a new branch 'cleaned'
dev-delorian@devlab:~/Projects/ironhack-devops-lab-conventional-commits/sandbox/clippy$ 
```

```console
$ git log --oneline v1.2.0..HEAD
5eb77ac (HEAD -> cleaned, tag: v2.0.0, main) chore: try the hook
601c775 fix stuff
65ec9e1 feat(stats)!: rename fields in /stats response
d0eabd5 chore(deps): bump fastapi
0a7feca wip
37dbc4f docs: update README
39ab6f6 fix(redirect): return 404 for unknown code
b5ed46c fix: handle empty url
0d2ba79 feat(api): add custom aliases
```

```console
$ git show 0a7feca
commit 0a7fecaf66b1f46efe2487603879903674cbcf13
Author: Clippy Team <team@clippy.dev>
Date:   Wed Dec 2 14:36:53 2026 +0100

    wip

diff --git a/history.txt b/history.txt
index 150ed8d..a996dcb 100644
--- a/history.txt
+++ b/history.txt
@@ -7,3 +7,4 @@
 7: fix: handle empty url
 8: fix(redirect): return 404 for unknown code
 9: docs: update README
+10: wip
```

```console
$ git show 601c775
commit 601c7753a02f338a710f2d9cb99de5f94ec7c048
Author: Clippy Team <team@clippy.dev>
Date:   Wed Dec 2 14:36:53 2026 +0100

    fix stuff

diff --git a/history.txt b/history.txt
index dfac354..289461a 100644
--- a/history.txt
+++ b/history.txt
@@ -10,3 +10,4 @@
 10: wip
 11: chore(deps): bump fastapi
 12: feat(stats)!: rename fields in /stats response
+13: fix stuff
```

`wip` -> `chore(history): record work in progress`

`fix stuff` -> `chore(history): add history entry`

#### Interactive Rebase

```console
$ git -c core.editor=nano rebase -i v1.2.0
[detached HEAD 502a0c5] chore(history): record work in progress
 Date: Wed Dec 2 14:36:53 2026 +0100
 1 file changed, 1 insertion(+)
[detached HEAD 709b085] chore(history): add history entry
 Date: Wed Dec 2 14:36:53 2026 +0100
 1 file changed, 1 insertion(+)
Successfully rebased and updated refs/heads/cleaned.
```

```
pick 0d2ba79 # feat(api): add custom aliases
pick b5ed46c # fix: handle empty url
pick 39ab6f6 # fix(redirect): return 404 for unknown code
pick 37dbc4f # docs: update README
pick 0a7feca # wip
pick d0eabd5 # chore(deps): bump fastapi
pick 65ec9e1 # feat(stats)!: rename fields in /stats response
pick 601c775 # fix stuff
pick 5eb77ac # chore: try the hook # empty
```

->

```
pick 0d2ba79 # feat(api): add custom aliases
pick b5ed46c # fix: handle empty url
pick 39ab6f6 # fix(redirect): return 404 for unknown code
pick 37dbc4f # docs: update README
reword 0a7feca # wip
pick d0eabd5 # chore(deps): bump fastapi
pick 65ec9e1 # feat(stats)!: rename fields in /stats response
reword 601c775 # fix stuff
pick 5eb77ac # chore: try the hook # empty
```

```console
$ git log --oneline main
5eb77ac (tag: v2.0.0, main) chore: try the hook
601c775 fix stuff
65ec9e1 feat(stats)!: rename fields in /stats response
d0eabd5 chore(deps): bump fastapi
0a7feca wip
37dbc4f docs: update README
39ab6f6 fix(redirect): return 404 for unknown code
b5ed46c fix: handle empty url
0d2ba79 feat(api): add custom aliases
1a8fe79 (tag: v1.2.0) feat(stats): add /stats
ee18738 feat(redirect): add /r/{code}
c00d1dd (tag: v1.0.0) fix: reject urls without scheme
bdad698 feat: add /shorten endpoint
3e24d93 Initial commit
$ git log --oneline cleaned
e47cfc4 (HEAD -> cleaned) chore: try the hook
709b085 chore(history): add history entry
cd9b885 feat(stats)!: rename fields in /stats response
217d2c5 chore(deps): bump fastapi
502a0c5 chore(history): record work in progress
37dbc4f docs: update README
39ab6f6 fix(redirect): return 404 for unknown code
b5ed46c fix: handle empty url
0d2ba79 feat(api): add custom aliases
1a8fe79 (tag: v1.2.0) feat(stats): add /stats
ee18738 feat(redirect): add /r/{code}
c00d1dd (tag: v1.0.0) fix: reject urls without scheme
bdad698 feat: add /shorten endpoint
3e24d93 Initial commit
```

```console
$ git diff main cleaned
```

```console
$ git rev-list --count main
git rev-list --count cleaned
14
14
```

```console
$ git status
On branch cleaned
nothing to commit, working tree clean
```

#### Break it

Why would doing this on main after others cloned it be a disaster? What does a teammate's git pull do when the history was rewritten?

Rewriting shared history changes commit hashes 
and causes local and remote branches to diverge. 
When teammates run git pull, Git may reject the operation 
or attempt to merge or rebase the divergent histories, 
depending on its configuration. 
This can lead to conflicts and duplicated commits. 
Therefore, shared history should not be rewritten without coordination with the team.

### Part 6

```console
$ cd ../..
$ ./verify.sh | tee verify.txt
== The hook ==
PASS  hooks/commit-msg exists and is executable
PASS  accepts: feat: add qr codes
PASS  accepts: fix(api): handle empty body
PASS  accepts: docs: update readme
PASS  accepts: chore(deps): bump fastapi
PASS  accepts: feat(stats)!: rename fields
PASS  accepts: refactor: split router
PASS  accepts: ci: add lint job
PASS  rejects: fixed stuff
PASS  rejects: wip
PASS  rejects: Feat: Capital type
PASS  rejects: feat:no space
PASS  rejects: feat: 
PASS  rejects: update
PASS  rejects: feature: wrong type
PASS  rejects: fix(): empty scope
PASS  the hook is switched on in the sandbox repository
== changelog.sh ==
PASS  lists the new features
PASS  lists the bug fixes
PASS  has a BREAKING section with the renamed fields
PASS  leaves out chore, wip and unstructured commits
PASS  only contains commits since the last tag (not v1.0.0 era)
INFO  yes: (Part 3, copy one line) a Documentation section lists update README
== next-version.sh (ready-made, shown for information: INFO lines never fail) ==
INFO  yes: seeded history (breaking change) gives 2.0.0
INFO  yes: one fix gives 1.0.1
INFO  yes: a feature and a fix give 1.1.0
INFO  yes: a BREAKING CHANGE footer gives 2.0.0
INFO  yes: only docs and chore commits give 1.0.0 (no release needed)
== Cleaning up the history ==
PASS  branch 'cleaned' exists in the sandbox
PASS  every commit on cleaned since v1.2.0 passes your hook
PASS  cleaned has the same number of commits as main (you reworded, not dropped)

ALL CHECKS PASSED (25/25)
```

```console
$ ./teardown.sh
./verify-teardown.sh
Lab environment removed.
PASS  sandbox/ is gone
```