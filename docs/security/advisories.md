# Published advisories

These are the security advisories published for AURHub on GitHub. The advisory itself is the source of
truth. Only fixed, public issues are listed here.

Data read from the GitHub advisory database on 2026-12-19.

| Advisory | CVE | Severity | Published | Package | Affected | Fixed in | Weakness | Summary |
|---|---|---|---|---|---|---|---|---|
| [GHSA-4882-75j4-vv7x](https://github.com/0x5t4l1n/AURHub/security/advisories/GHSA-4882-75j4-vv7x) | none | High | 2026-05-21 | `archstore-git` | `1.0.0.r0.g0000000-1` | `v0.2.r0.g6e020a9-1` | CWE-22, CWE-23 | Path traversal vulnerability in ArchStore |

## What to do

Run the latest release. The current release is **v0.2**. If you installed `archstore-git` from the AUR,
rebuild it to get the newest version.

## Keeping this page current

This list is updated by hand. To read the current advisories yourself:

```bash
gh api repos/0x5t4l1n/AURHub/security-advisories --jq '.[] | select(.state=="published") | .ghsa_id + " " + .summary'
```
