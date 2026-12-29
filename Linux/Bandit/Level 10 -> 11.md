# Bandit Level 10 → 11 — Decode Base64 data

## **Objective:**

Find the password stored in `data.txt`. The file contains Base64-encoded data that must be decoded.

**Terminal:**

```bash
bandit10@bandit:~$ ls data.txt
bandit10@bandit:~$ cat data.txt
VGhlIHBhc3N3b3JkIGlzIHBZZk9ZNkh3VXNEajVyTDlVdnloVTdNQ212OHZONVJvCg==
bandit10@bandit:~$ base64 -d data.txt
The password is pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro
```

## **Steps:**

1. Used `ls` to check the current directory and found `data.txt`.

2. Used `cat data.txt` to display the file contents.

3. Recognized that the text looked like encoded data rather than an ordinary readable sentence.

4. Identified Base64 as the encoding format from the level description.

5. Used the command `base64 -d data.txt` to decode the contents of the file.

6. Examined the decoded output and found the password for the next level.

## **Password extraction:**

The decoded output displayed:

`The password is [password]`

The password appeared immediately after the words `The password is`.

## **What I learned:**

- **Base64:** A method of representing data using a set of letters, numbers, and symbols. It is an encoding format, not encryption.

- `**base64**`**:** A Linux command-line utility used to encode or decode Base64 data.

- `**-d**`**:** An option that tells `base64` to decode the input.

- `**base64 -d data.txt**`**:** Reads the Base64-encoded contents of `data.txt` and displays the decoded result.

- **Encoding vs. decoding:** Encoding converts data into another representation; decoding converts it back to its original form.

**Important:** Base64 is not a security mechanism. Anyone who has the encoded text can decode it without a secret key.
