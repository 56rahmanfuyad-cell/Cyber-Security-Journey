| Level     | Objective / What you did                                                                               | Key commands and concepts                                |
| --------- | ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------- |
| **0 → 1** | Connected to the server and read `readme` to get the password.                                         | `ssh`, `ls`, `cat`                                       |
| **1 → 2** | Read a file named `-`, which Linux can interpret as a special argument.                                | `cat`, `./-`, relative paths                             |
| **2 → 3** | Read a file whose name contained spaces.                                                               | Quotes (`" "`), `cat`                                    |
| **3 → 4** | Entered `inhere` and found a hidden file.                                                              | `cd`, `ls -a`, hidden files                              |
| **4 → 5** | Identified the human-readable file among several files.                                                | `file`, `cat`, `./*`                                     |
| **5 → 6** | Found a 1,033-byte, human-readable, non-executable file.                                               | `find`, `-type f`, `-size`, `file`, `ls -l`, permissions |
| **6 → 7** | Searched the entire filesystem for a 33-byte file owned by `bandit7` and belonging to group `bandit6`. | `find /`, `-user`, `-group`, `2>/dev/null`, `/` vs `.`   |
| **7 → 8** | Searched `data.txt` for the word `millionth` and extracted the password from the matching line.        | `grep`                                                   |
| **8 → 9** | Found the only line in `data.txt` that occurred once.                                                  | `sort`, `uniq -u`, pipe (`\|`)                           |
