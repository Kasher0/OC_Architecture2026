# Lab 8 — Bandit 0–12, and my first bash script

Pair: Kazhymurat / Arsen Date: 13/12/26

## Levels

* **0 → 1:** `cat readme`

  The goal points to a `readme` file in the home directory, and `ls` confirmed it was right there.

* **1 → 2:** `cat ./-`

  A bare `-` makes `cat` read from standard input, so adding `./` tells it to open the file named `-` in the current directory instead.

* **2 → 3:** `cat "./--spaces in this filename--"`

  Double quotes keep the spaces together as a single argument, while the `./` prefix stops the leading dashes from being treated as command flags.

* **3 → 4:** `ls -la inhere && cat inhere/...Hiding-From-You`

  Because the target file is hidden inside `inhere`, `ls -la` was required to display dot-prefixed entries before viewing it with `cat`.

* **4 → 5:** `file inhere/* && cat inhere/-file07`

  Only one file in `inhere/` holds readable text, so checking every entry with `file` singled out `-file07` as `ASCII text` among binary files.

* **5 → 6:** `find inhere -type f -size 1033c ! -executable -exec cat {} +`

  The prompt gives three exact constraints—a regular file, 1033 bytes (`1033c`), and non-executable (`! -executable`)—which `find` matches in one pass.

* **6 → 7:** `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null -exec cat {} +`

  Filtering from `/` by owner, group, and 33-byte size finds the file anywhere on the disk, while `2>/dev/null` suppresses permission-denied errors.

* **7 → 8:** `grep "millionth" data.txt`

  Since the password appears right beside the keyword `millionth` in a large text file, `grep` pulls out just that matching line.

* **8 → 9:** `sort data.txt | uniq -u`

  `uniq -u` outputs lines that occur only once, and sorting `data.txt` beforehand groups identical lines together so `uniq` can compare adjacent rows.

* **9 → 10:** `strings data.txt | grep "==="`

  `strings` extracts printable text sequences from the binary `data.txt` file, and `grep` narrows the output down to lines marked with `===`.

* **10 → 11:** `base64 -d data.txt`

  The level instructions note that `data.txt` holds Base64-encoded text, so running `base64 -d` restores the readable message.

* **11 → 12:** `tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt`

  Every letter in the file is shifted by 13 places (ROT13), so `tr` swaps the two halves of the alphabet to decode the original text.

* **12 → 13:** `cd "$(mktemp -d)" && cp ~/data.txt . && xxd -r data.txt > data.bin` (followed by iterative `file` and `gunzip` / `bunzip2` / `tar -xf`)

  Inside a writable temporary directory, `xxd -r` converts the hexdump back into binary form, and inspecting each stage with `file` shows whether to decompress with `gunzip`, `bunzip2`, or `tar -xf` until plain ASCII text is reached.

## The script

`scripts/bandit.sh` streamlines SSH logins to OverTheWire Bandit levels on port `2220`. Run it by supplying the desired level number as a single argument:

```
./scripts/bandit.sh <level>

```

Before initiating the SSH session, the script checks that exactly one argument was provided, verifies that it contains only digits, and ensures the level falls within the valid range (`0`–`34`).

## Evidence

* `evidence/script-run-level-5.txt` — terminal recording of the script connecting as `bandit5`.

* `evidence/script-run-no-argument.txt` — error output and non-zero exit code when called without arguments.

* `evidence/shellcheck-clean.txt` — clean `ShellCheck` run reporting zero issues.