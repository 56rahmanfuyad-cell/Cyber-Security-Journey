# Bandit Level 11 → 12 — Decode ROT13 text

## **Objective:**

Find the password stored in `data.txt`. All uppercase and lowercase letters have been rotated by 13 positions using ROT13.

**Terminal:**

```bash
bandit11@bandit:~$ ls data.txt 
bandit11@bandit:~$ cat data.txt 
Gur cnffjbeq vf TEBbmJCB8DlA0zTewHxVQ0JPLxMvDkeA
bandit11@bandit:~$ tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt
The password is GROozWPO8QyN0mGrjUkID0WCYkZiQxrN
```

## **Steps:**

1. Used `ls` to check the current directory and found `data.txt`.

2. Used `cat data.txt` to display the contents of the file.

3. Recognized that the text was readable-looking but encoded using ROT13, as described in the level goal.

4. Understood that ROT13 shifts every letter 13 positions forward in the alphabet.

5. Learned that the alphabet has 26 letters, so it can be divided into two halves:

   - `A-M` maps to `N-Z`.

   - `N-Z` maps back to `A-M`.

6. Used the `tr` command to replace each encoded letter with its corresponding ROT13 letter.

7. Used `< data.txt` to provide the file contents as input to `tr`.

8. Examined the decoded output and found the password for the next level.

## **Password extraction:**

The decoded output displayed:

`The password is [password]`

The password appeared immediately after the words `The password is`.

## **What I learned:**

- **ROT13:** A simple letter-substitution technique that shifts every letter 13 positions through the alphabet.

- `**tr**`**:** A Linux command used to translate or replace characters.

- `**A-Za-z**`**:** Represents all uppercase (`A-Z`) and lowercase (`a-z`) English letters.

- `**N-ZA-Mn-za-m**`**:** Represents the replacement letters in ROT13 order:

  - `N-Z` replaces `A-M`.

  - `A-M` replaces `N-Z`.

  - `n-z` replaces `a-m`.

  - `a-m` replaces `n-z`.

- `**< data.txt**`**:** Redirects the contents of `data.txt` into the command as input.

- **Character mapping:** `tr` matches characters by their positions in the two sets and replaces them accordingly.

- **ROT13 is reversible:** Applying ROT13 twice returns the original text.

**Important:** ROT13 is not encryption. It is a simple encoding technique and provides no real security.
