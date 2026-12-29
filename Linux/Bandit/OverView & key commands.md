| Level                   | What you did                                                               | Key commands and concepts                                             |
| ----------------------- |:--------------------------------------------------------------------------:|:---------------------------------------------------------------------:|
| **0 → 1**               | Connected to the server and read `readme` for the password.                | `ssh`, `ls`, `cat`                                                    |
| **1 → 2**               | Read a file named `-`.                                                     | `cat`, `./-`, relative paths                                          |
| **2 → 3**               | Read a file whose name contained spaces.                                   | Quotes (`" "`), `cat`                                                 |
| **3 → 4**               | Entered `inhere` and found a hidden file.                                  | `cd`, `ls -a`, hidden files                                           |
| **4 → 5**               | Identified the human-readable file among several files.                    | `file`, `cat`, `./*`                                                  |
| **5 → 6**               | Found a 1,033-byte, human-readable, non-executable file.                   | `find`, `-type f`, `-size`, `file`, `ls -l`, permissions              |
| **6 → 7**               | Found a 33-byte file owned by `bandit7` and belonging to group `bandit6`.  | `find /`, `-user`, `-group`, `2>/dev/null`, `/` vs `.`                |
| **7 → 8**               | Searched `data.txt` for `millionth` and extracted the password.            | `grep`                                                                |
| **8 → 9**               | Found the only line in `data.txt` that occurred once.                      | `sort`, `uniq -u`, pipe (`\|`)                                        |
| **9 → 10**              | Found human-readable strings in a binary file and identified the password. | `strings`, `grep`, `=`                                                |
| **10&nbsp; → &nbsp;11** | Decoded a Base64-encoded file to reveal the password.                      | `base64 -d`, Base64 encoding                                          |
| **11 → 12**             | Decoded a ROT13-encrypted message.                                         | `tr`, character ranges, ROT13                                         |
| **12 → 13**             | Reversed a hexdump and repeatedly decompressed and extracted nested files. | `mktemp -d`, `xxd -r`, `file`, `mv`, `gzip -d`, `bzip2 -d`, `tar -xf` |
