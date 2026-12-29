# Bandit Level 9 → 10 — Find readable strings in a binary file

## **Objective:** Find the password inside `data.txt`. It is hidden among human-readable strings and is preceded by several `=` characters.

```bash
bandit9@bandit:~$ ls data.txt
#N�ڊh��k֚�<�e�g���dvf���k��s���Xc�|���a{��v�ot�E���ӳ�;JL��!���έ�*�)...........
#this is unrecognizeable binary data
bandit9@bandit:~$ strings data.txt
#HKp:D
#}7;========== the
#so on..... way too many outputs
========== B0s2khmbT9u0geKuOoVGW3JZKhndE3BG
#here as well
```

**Steps:**

1. Checked the current directory using `ls` and found `data.txt`.

2. Recognized that the file contained binary data, meaning it might not display properly using `cat`.

3. Used `strings data.txt` to extract and display readable sequences of characters from the file.

4. Examined the output and looked for a readable string preceded by several `=` characters, as mentioned in the challenge.

5. Identified the matching string, which contained the password for the next level.

**Password extraction:** The `strings` command displayed readable text from `data.txt`. By looking for the string preceded by several `=` characters, I identified the password for `bandit10`.

**What I learned:**

- `strings` extracts readable sequences of characters from files, including binary files.

- Binary files may contain data that is not directly readable using `cat`.

- `strings` is useful when searching for readable text hidden among non-readable data.
