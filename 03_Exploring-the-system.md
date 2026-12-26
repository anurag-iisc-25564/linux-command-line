# 03. Exploring the system

## 3.1 Anatomy of a linux command

![alt text](images/image-2.png)

### Command

```Bash
cd ~/learning/python

ls -lt --reverse chapter_10_data
```

### Output

```Bash
total 12
-rw-rw-r-- 1 anurag anurag  54 Dec 26 10:34 results.txt
-rw-rw-r-- 1 anurag anurag  81 Dec 26 10:36 results.csv
-rw-rw-r-- 1 anurag anurag 249 Dec 26 10:42 config.json
```

- **Short and long options** - the following commands are equivalent

```Bash
ls -l -t -r
ls -ltr
ls -lt --reverse
```


## 3.2 Exploring `ls` in depth

|Option	|Purpose|
|---|--
|-a	|Include hidden files|
|-A	|Include hidden files except . and ..|
|-l	|Detailed listing|
|-h|	Human-readable sizes|
|-S	|Sort by size, largest first|
|-t	|Sort by modification time, newest first|
|-r	|Reverse sorting order|
|-d|	Display directory itself|
|-F|	Append file-type indicators|


- **Identifying entries visually**

### Command

```Bash
ls -AF
```

### Output

```Bash
.git/                     02_Variables-and-dataTypes.ipynb  04_Working-with-lists.ipynb      06_Dictionaries-and-sets.ipynb        08_Functons.ipynb                                 10_Files-and-exceptions.ipynb  README.md
01_Getting-started.ipynb  03_Introducing-list.ipynb         05_Conditional-statements.ipynb  07_User-inputs-and-while-loops.ipynb  09_Classes-and-Object-Oriented-Programming.ipynb  11_Testing-your-code.ipynb     chapter_10_data/
```



|Symbol|	Meaning|
|---|-
|/|	Directory|
|*	|Executable regular file|
|@	|Symbolic link|
|\\|	Named pipe|
|=	|Socket|
| Nothing | regular file     |


- Understanding output of `ls -l` command

![alt text](images/image-3.png)

![alt text](images/image-4.png)

|Character	|Meaning|
|---|-
|-|	Regular file|
|d|	Directory|
|l|	Symbolic link|
|c|	Character device|
|b |	Block device|


- The remaining nine characters represent permissions
  1. `r` - Read
  2. `w` - Write
  3. `x` - Execute
  4. `-` - Corresponding permission absent

## 3.3 Determining file type using `file`

- The `file` command examines file properties, characteristic byte patterns and content to identify its type

### Commands

```Bash
file chapter_10_data/results.csv
file chapter_10_data/config.json
file 01_Getting-started.ipynb
```

### Outputs

```Bash
chapter_10_data/results.csv: CSV ASCII text
chapter_10_data/config.json: JSON text data
01_Getting-started.ipynb: JSON text data
```

> Under the hood, a jupter notebook is a structured JSON document containing information, VS Code reads and renders it as an interactive notebook.

## 3.4 Viewing file contents using `less`

 - `less` is a **pager**, a program that allows you to view and navigate text files directly inside the terminal.

### Command 

```Bash
less chapter_10_data/config.json
```

### Output

![alt text](images/image-5.png)

|Key|	Operation|
|---|-
|↑ / ↓|	Move one line|
|Space|	Move forward one page|
|b|	Move backward one page|
|g|	Beginning of file|
|G|	End of file|
|/word|	Search forward|
|n|	Next match|
|N|	Previous match|
|h|	Help|
|q |	Quit|



## 3.5 Symbolic links

- A **symbolic link**, also called a soft link or symlink, is a special file containing a path to another file or directory.

### Command

```Bash
ls -l /usr/bin/python3
file /usr/bin/python3
```

### Output

```Bash
lrwxrwxrwx 1 root root 10 Mar 21  2026 /usr/bin/python3 -> python3.14
/usr/bin/python3: symbolic link to python3.14
```


- This means that system's `/usr/bin/python3` points to the `python3.14` executable.

## 3.6 Hard links

- **Inode** - An inode is a filesystem data structure that stores information about a file, including:
    1. Ownership
    2. Permissions
    3. File size
    4. Timestamps
    5. References to stored data
    6. Hard link count
  

![alt text](images/image-6.png)

> **Hard link** gives another name to the same underlying file. Even after deleting the actual file data  can stiull be accessed, 
> **Symbolic link** works similarly to a desktop shortcut, deleting the orginal file leads to a *Broken or dangling symbolic link*



