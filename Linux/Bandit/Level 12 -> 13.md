# Bandit Level 12 → 13 — Reverse a Hexdump and Decompress Multiple Layers

## Objective

The password for the next level is stored in `data.txt`. The file contains a hexdump of a file that has been compressed and archived multiple times.

Our task is to reverse the hexdump, identify each file format, and decompress or extract each layer until we reach readable text.

## Terminal

The transcript below shows the challenge process. The long hexdump produced by `cat data.txt` is retained so the original input can be reviewed.

```bash
bandit12@bandit:~$ mktemp -d
/tmp/tmp.3qoeOskeYJ

bandit12@bandit:~$ cd /tmp/tmp.3qoeOskeYJ

#bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ cp ~/data.txt .
#cp: error writing './data.txt': Disk quota exceeded
#..............[troubleshooted sequence]
#bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ rm /tmp/tmp.3qoeOskeYJ/data.txt


bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ cp ~/data.txt .

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ ls -lh data.txt
rw-r----- 1 bandit12 bandit12 2.6K Dec 29 06:47 data.txt

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ file data.txt
data.txt: ASCII text

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ cat data.txt
00000000: 1f8b 0808 0106 de6a 0203 6461 7461 322e  .......j..data2.
00000010: 6269 6e00 0144 02bb fd42 5a68 3931 4159  bin..D...BZh91AY
#..............................all of hexdump..........................
00000240: c6b8 1500 6d7a a3c2 ab61 ec16 b973 1128  ....mz...a...s.(
00000250: 0dff 8bb9 229c 2848 546d 5176 00b7 c66d  ....".(HTmQv...m
00000260: 4044 0200 00                             @D...

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ xxd -r data.txt > data2

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ ls -lh data2
-rw-rw-r-- 1 bandit12 bandit12 613 Dec 29 06:55 data2

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ file data2
data2: gzip compressed data, was "data2.bin", last modified: Sun Oct 25 13:37:05 2026, max compression, from Unix, original size modulo 2^32 580

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ gzip -d data2
gzip: data2: unknown suffix -- ignored

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ mv data2 data2.gz

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ gzip -d data2.gz

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ ls -lh
total 8.0K
-rw-r----- 1 bandit12 bandit12 2.6K Dec 29 06:47 data.txt
-rw-rw-r-- 1 bandit12 bandit12  580 Dec 29 06:55 data2

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ file data2
data2: bzip2 compressed data, block size = 900k

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ mv data2 data2.bz2

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ bzip2 -d data2.bz2

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ ls -lh
total 8.0K
-rw-r----- 1 bandit12 bandit12 2.6K Dec 29 06:47 data.txt
-rw-rw-r-- 1 bandit12 bandit12  441 Dec 29 06:55 data2

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ file data2
data2: gzip compressed data, was "data4.bin", last modified: Sun Oct 25 13:37:05 2026, max compression, from Unix, original size modulo 2^32 20480

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ mv data2 data2.gz

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ gzip -d data2.gz

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ ls -lh
total 24K
-rw-r----- 1 bandit12 bandit12 2.6K Dec 29 06:47 data.txt
-rw-rw-r-- 1 bandit12 bandit12  20K Dec 29 06:55 data2

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ file data2
ata2: POSIX tar archive (GNU)

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ tar -xf data2

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ ls -lh
total 36K
-rw-r----- 1 bandit12 bandit12 2.6K Dec 29 06:47 data.txt
-rw-rw-r-- 1 bandit12 bandit12  20K Dec 29 06:55 data2
-rw-r--r-- 1 bandit12 bandit12  10K Oct 25 13:37 data5.bin

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ file data5.bin
data5.bin: POSIX tar archive (GNU)

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ tar -xf data5.bin

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ ls -lh
total 40K
-rw-r----- 1 bandit12 bandit12 2.6K Dec 29 06:47 data.txt
-rw-rw-r-- 1 bandit12 bandit12  20K Dec 29 06:55 data2
-rw-r--r-- 1 bandit12 bandit12  10K Oct 25 13:37 data5.bin
-rw-r--r-- 1 bandit12 bandit12  226 Oct 25 13:37 data6.bin

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ file data6.bin
data6.bin: bzip2 compressed data, block size = 900k

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ mv data6.bin data6.bz2

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ bzip2 -d data6.bz2

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ ls -lh
total 48K
-rw-r----- 1 bandit12 bandit12 2.6K Dec 29 06:47 data.txt
-rw-rw-r-- 1 bandit12 bandit12  20K Dec 29 06:55 data2
-rw-r--r-- 1 bandit12 bandit12  10K Oct 25 13:37 data5.bin
-rw-r--r-- 1 bandit12 bandit12  10K Oct 25 13:37 data6

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ file data6
data6: POSIX tar archive (GNU)

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ tar -xf data6

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ ls -lh
total 52K
-rw-r----- 1 bandit12 bandit12 2.6K Dec 29 06:47 data.txt
-rw-rw-r-- 1 bandit12 bandit12  20K Dec 29 06:55 data2
-rw-r--r-- 1 bandit12 bandit12  10K Oct 25 13:37 data5.bin
-rw-r--r-- 1 bandit12 bandit12  10K Oct 25 13:37 data6
-rw-r--r-- 1 bandit12 bandit12   79 Oct 25 13:37 data8.bin

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ file data8.bin
data8.bin: gzip compressed data, was "data9.bin", last modified: Sun Oct 25 13:37:05 2026, max compression, from Unix, original size modulo 2^32 49

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ mv data8.bin data8.gz

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ gzip -d data8.gz

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ ls -lh
total 52K
-rw-r----- 1 bandit12 bandit12 2.6K Dec 29 06:47 data.txt
-rw-rw-r-- 1 bandit12 bandit12  20K Dec 29 06:55 data2
-rw-r--r-- 1 bandit12 bandit12  10K Oct 25 13:37 data5.bin
-rw-r--r-- 1 bandit12 bandit12  10K Oct 25 13:37 data6
-rw-r--r-- 1 bandit12 bandit12   49 Oct 25 13:37 data8

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ file data8
data8: ASCII text

bandit12@bandit:/tmp/tmp.3qoeOskeYJ$ cat data8
The password is qQYQiHOBPR8zR61qxYqX45quvihF2uzk
```

## Steps

### 1. Create a temporary directory

We used:

- `mktemp -d` — creates a temporary directory with a unique name.
- `cd` — enters that directory.

The temporary directory keeps the repeated decompression and extraction work separate from the original file.

### 2. Copy the original file

We copied `data.txt` into the temporary directory:

```
cp ~/data.txt .
```

The first copy attempt failed with a disk quota error and left an empty file behind. We removed that empty file with `rm` and retried the copy successfully.

**Troubleshooting note:** The initial copy failed due to a disk quota error, leaving behind an empty file. I removed that file using `rm` and retried the copy successfully. This was specific to my session and is not part of the normal Bandit challenge.

### 3. Understand and reverse the hexdump

We checked the file:

```
file data.txt
```

It returned `ASCII text`. This is because `data.txt` contains a hexdump: a text representation of binary data. It does not mean the original compressed content is ordinary readable text.

We reversed the hexdump:

```
xxd -r data.txt > data2
```

- `xxd` displays binary data in hexadecimal form.
- `-r` reverses a hexdump back into binary data.
- `>` sends the result into a file named `data2`.

### 4. Identify and decompress each layer

We repeatedly used `file` to identify the format.

The process was:

1. GZIP → rename to `.gz`, then `gzip -d`.

2. BZIP2 → rename to `.bz2`, then `bzip2 -d`.

3. GZIP → rename to `.gz`, then `gzip -d`.

4. TAR → extract using `tar -xf`.

5. TAR → extract using `tar -xf`.

6. BZIP2 → rename to `.bz2`, then `bzip2 -d`.

7. TAR → extract using `tar -xf`.

8. GZIP → rename to `.gz`, then `gzip -d`.

After each operation, we checked the resulting file using `file` and sometimes `ls -lh`.

For GZIP and BZIP2, we renamed the files to use the expected `.gz` or `.bz2` suffix before decompressing them. This was necessary because the first `gzip -d data2` attempt reported an unknown suffix.

After each operation, we checked the resulting file with `file` and continued with the appropriate command.

### 5. Read the final file

Eventually, `file data8` returned:

```
data8: ASCII text
```

That meant we had reached readable text. We displayed it using:

```
cat data8
```

## Password extraction

The final command was:

```
cat data8
```

Output:

```
The password is qQYQiHOBPR8zR61qxYqX45quvihF2uzk
```

This is the password needed to log in to Bandit Level 13.

## What I learned

| Command     | What it does                                      |
| ----------- | ------------------------------------------------- |
| `mktemp -d` | Creates a temporary directory with a unique name. |
| `cd`        | Changes the current directory.                    |
| `cp`        | Copies files.                                     |
| `rm`        | Removes files.                                    |
| `file`      | Identifies a file's format.                       |
| `cat`       | Displays file contents.                           |
| `xxd -r`    | Reverses a hexdump back into binary data.         |
| `>`         | Redirects output into a file.                     |
| `mv`        | Renames or moves files.                           |
| `gzip -d`   | Decompresses a GZIP file.                         |
| `bzip2 -d`  | Decompresses a BZIP2 file.                        |
| `tar -xf`   | Extracts files from a TAR archive.                |
| `ls -lh`    | Lists files with human-readable sizes.            |

## Important things to remember

- **A hexdump is not the original binary file.** Use `xxd -r` to reverse it.
- **Use `file` when you do not know a file's format.** It helps you choose the correct next command.
- **GZIP and BZIP2 are compression formats.** They reduce file size.
- **TAR is an archive format.** It groups files together; extracting it is different from decompressing a GZIP or BZIP2 file.
- **File extensions can matter to commands.** Renaming a file to `.gz` or `.bz2` can be necessary when the decompression command expects that suffix.
- **A file can contain multiple layers.** Keep identifying and processing each layer until you reach readable text.

## Overall lesson

Do not assume a file is compressed only once. Identify its format, use the correct command to decompress or extract it, and repeat until you reach the actual contents.
