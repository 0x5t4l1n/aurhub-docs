# PKGBUILD scanner

Anyone can upload a package to the AUR, and a PKGBUILD is a shell script that runs on your machine
when you build the package. AURHub scans the PKGBUILD before you install and gives it a **risk score from 0 to 100**.

!!! warning "A heuristic, not a verdict"
    The scanner matches patterns. A low score does not mean a package is safe, and a high score does not
    always mean it is malicious. Read the PKGBUILD for anything you do not already trust.

## Risk levels

| Score | Level |
|---|---|
| 0 to 9 | safe |
| 10 to 39 | low |
| 40 to 69 | warning |
| 70 to 100 | critical |

## How the score is built

| Finding | Severity | Adds |
|---|---|---|
| Dangerous command (see below) | critical | 25 each |
| Suspicious command (see below) | warning | 5 each |
| No strong checksum anywhere (sha256, sha512 or b2) | warning | 10 |
| A source entry without a strong checksum | warning | 5 each |
| A source downloaded over plain `http://` | warning | 5 each |
| Empty or unretrievable PKGBUILD | warning | starts at 20 |
| Metadata and best-practice notes (for example no `check()` function) | info | 0 |

Each pattern is counted once per scan. The score is capped at 100. VCS sources (`git+`, `hg+`, `svn+`,
`bzr+`, `fossil+`) are not flagged for missing checksums.

## Dangerous commands (critical)

- `curl ... | sh` or `bash`, `wget ... | sh` or `bash`, and `curl ... | python`
- Process or command substitution that runs downloaded code, for example `bash <(curl ...)`, `source <(curl ...)`, `sh -c "$(curl ...)"`
- `eval $(...)`
- `rm -rf` on system paths such as `/`, `/home`, `/etc`, `/usr`, `/var`
- `chmod 777` and `chmod +s` (world-writable and SUID or SGID)
- `/dev/tcp/` socket access, `nc -e` or `nc -l`, and `mkfifo ... | sh` (backdoor shapes)

## Suspicious commands (warning)

`curl`, `wget`, `git clone`, `pip install`, `npm install -g`, `sudo`, `systemctl enable` or `start`,
`dd if=`, `mkfs.`, `eval`, and `exec`. These are often legitimate in a build, so each adds only a little.

## Details

- Findings include the line number and the line (up to 200 characters).
- Shell line continuations are joined first, so `curl ... \` followed by `| sh` is still caught.
- Comment lines are skipped.
- Local files named in `source=()` or `install=` are read and scanned too, without evaluating any shell code. At most 12 are read, and the scan notes when remote or extra files were not covered.

## Limits

- It does not run the PKGBUILD and cannot see code fetched at build time.
- Obfuscated or encoded commands can evade pattern matching. The project keeps evasion tests (`test_scanner_evasion.py`) and adds to them as bypasses are found.
- It does not scan the compiled result, or the upstream source code the package builds.
