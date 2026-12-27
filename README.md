# Linux File Permission Audit and Hardening

- **Lead author** — David Carrión Juan
- **GitHub** — [dcarrion010](https://github.com/dcarrion010)
- **Baseline review** — Completed
- **Remediation verification** — Completed
- **Environment** — Linux, Bash, GNU Coreutils (`ls`, `chmod`, `stat`)
- **Scope** — Five files and the `drafts/` subdirectory under `/home/researcher2/projects`

## 1. Project Overview

This assessment reviewed Linux discretionary access controls against three requirements. Users in the `others` class must have no write access to project files. The archive `.project_x.txt` must be read-only for the owner and owning group, with no access for `others`. Ordinary access through `drafts/` must be restricted to its owner, `researcher2`.

## 2. Baseline Inspection

```bash
cd /home/researcher2/projects && ls -la
```

`ls -la` showed the mode, owner, and owning group of each entry, including `.project_x.txt`. The six project entries belonged to `researcher2` and the `research_team` group. The leading dot hides the archive from a default listing. Its access permissions are set independently.

![Initial directory listing showing file modes, owners, and the hidden archive](docs/evidence/01-baseline-permissions.png)

| Resource | Baseline permissions | Octal mode | Finding |
| --- | --- | --- | --- |
| `project_k.txt` | `-rw-rw-rw-` | `0666` | Fail. The `others` class had write access. |
| `project_m.txt` | `-rw-r-----` | `0640` | Pass. The `others` class had no access. |
| `project_r.txt` | `-rw-rw-r--` | `0664` | Pass. The `others` class had read access only. |
| `project_t.txt` | `-rw-rw-r--` | `0664` | Pass. The `others` class had read access only. |
| `.project_x.txt` | `-rw--w----` | `0620` | Fail. The owner and group had write access, and the group lacked read access. |
| `drafts/` | `drwx--x---` | `0710` | Fail. The owning group had traversal permission. |

In `-rw-rw-rw-`, the first character (`-`) identifies a regular file. Positions 2–4 apply to the owner, 5–7 to the owning group, and 8–10 to `others`. Each `rw-` grants read and write access and leaves execute unset.

For a directory, the first character is `d`. The read bit allows listing entry names. The execute bit allows traversal and lookup by known name. Access to an entry also depends on the permissions that apply to that entry.

## 3. Remediation

From `/home/researcher2/projects`, the commands changed the modes on three paths:

```bash
chmod o-w -- project_k.txt && chmod 0440 -- .project_x.txt && chmod 0700 -- drafts
```

| Resource | Before | After | Change |
| --- | --- | --- | --- |
| `project_k.txt` | `0666` | `0664` | Removed write access for `others` and preserved the remaining bits. |
| `.project_x.txt` | `0620` | `0440` | Set read-only access for the owner and owning group. |
| `drafts/` | `0710` | `0700` | Restricted directory traversal and listing to the owner under the standard mode bits. |

## 4. Verification and Acceptance Criteria

`stat` checked the symbolic and octal modes of all six entries, then confirmed the owner of `drafts/`.

```bash
stat -c '%A %a %n' -- project_*.txt .project_x.txt drafts && stat -c '%U %a %n' -- drafts
```

![Terminal output verifying all six final permission modes and researcher2 ownership of drafts](docs/evidence/02-remediation-verification.png)

Verification passed. All five files had the `others` write bit cleared, the archive matched `0440`, and `drafts/` matched `0700` with `researcher2` as its owner. The modes of `project_m.txt`, `project_r.txt`, and `project_t.txt` matched the baseline.

## 5. Security Considerations

The verification covered standard Linux mode bits. Effective access on a system with extended ACLs also requires inspecting those ACLs. Mode `0440` prevents ordinary writes to the archive's contents. Renaming or deleting the archive depends on permissions and controls on the parent directory.
