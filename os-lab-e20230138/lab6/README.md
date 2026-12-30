# Lab 6 — Permissions and Access Paths: individual report

- Student name/ID: TEAV Encheng (e20230138)
- Ubuntu username: gic-teav-encheng
- My values (`oslab values lab6`): notice policy = The owner may change the file. The owner's group may read it and list the folder. Others have no access.
                                   box = sealed-silver
- Files: `evidence/policy.txt`, `evidence/traversal.txt`, `evidence/checkpoint.txt` (if you saved it)

## What I Did

| Path | The mode I set | The part of my policy it follows |
|---|---|---|
| `private/` | `700` (`rwx------`) | Nobody else may enter `private/`; only I (`u`) have full access (`rwx`) to my private folder |
| `private/record.txt` | `600` (`rw-------`) | Only I (`u`) may read and change `private/record.txt` (`rw-`); group and others have no access |
| `shared/` | `750` (`drwxr-x---`) | Matches the `750` target for `shared/` in my notice policy (owner `rwx`, group `rx` to list/traverse, others none) |
| `shared/notice.txt` | `640` (`-rw-r-----`) | Matches the `640` target for `shared/notice.txt` in my notice policy (owner `rw-`, group `r--`, others none) |

## What I Tested, and What I Only Reasoned

| Claim | A real test (command and result) | Only reasoning (and what is missing to prove it) |
|---|---|---|
| I can read and append to the private record | Ran `cat private/record.txt`, `printf 'owner update\n' >> private/record.txt`, and `test -x private/record.txt`—read succeeded, line appended, and `not executable` printed | Nothing missing for my own account's read/write/non-executable check on `private/record.txt` |
| A folder without `x` stops me from reading a file inside it | Set `chmod 600 demo/sealed-silver`, ran `ls demo/sealed-silver` and `cat demo/sealed-silver/item.txt` (failed with `Permission denied`), then restored `chmod 700 demo/sealed-silver` and ran `cat demo/sealed-silver/item.txt` (printed `inside`), saved in `evidence/traversal.txt` | This tested `demo/sealed-silver` as my own user; a real multi-user check would require testing from another account rather than inferring behavior for other users |
| Another student could (or could not) read my notice | Ran `namei -l "$PWD/shared/notice.txt"` and saw `oslab-work` (`drwx------`) and `lab6` (`drwx------`) block traversal for other users even when `shared/` is `750` and `shared/notice.txt` is `640` | Reasoning from `namei -l` output that another student cannot traverse into `oslab-work` or `lab6` without a parent directory mode change; missing a live test from a second student account |

## Explanation

Removing the execute (`x`) bit on `demo/sealed-silver` (`chmod 600`) prevented traversing the directory by name to open `demo/sealed-silver/item.txt`, causing `cat` to fail with `Permission denied`. `ls demo/sealed-silver` could read directory entry names when read (`r`) access applied, whereas `cat` needed directory search (`x`) permission to resolve `item.txt` inside the folder, which worked again after restoring `chmod 700`. A file mode like `644` does not override a `700` parent folder because Linux resolves a path step-by-step from `/` down and checks execute (`x`) permission on every ancestor directory first. If an ancestor denies traversal, path resolution stops there and the target file's mode is never reached.

## What My Tests Do Not Prove

My tests run only as `gic-teav-encheng` and do not observe live `Permission denied` or read output from another student's account. Proving what a peer actually sees would require a second account or an instructor-prepared test user (`sudo` is not used for this lab).

## Plus / Challenge (only if you did them)

<Include your `evidence/plus.txt` output if you completed the symbolic `chmod` Plus task or the `( umask 077; ... )` Challenge task.>

## AI Note (optional)

Checked `chmod` mode calculations and `namei -l` path-resolution behavior with AI assistance, then verified every mode and traversal result directly with `stat`, `cat`, `namei -l`, and `oslab check lab6`.