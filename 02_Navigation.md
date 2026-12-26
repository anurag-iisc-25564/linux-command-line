# 02. Navigation

## 2.1 Understanding the linux filesystem

- Linux organises files and directories into a hierarchial tree structure

![alt text](images/image.png)


|Directory	|Purpose|
|---|--
|/	|Root of the filesystem|
|/home	|Users' home directories| 
|/home/anurag	|Your home directory|
|/usr/bin	|Executable programs|
|/etc	|System configuration|
|/tmp	|Temporary files|
|/var	|Frequently changing system data|
|/root	|Root user's home directory|

### Command

```Bash
cd learning
tree
```

### Output
![alt text](images/image-1.png)

## 2.2 Current working directory - `pwd`

- `pwd` stands for *print working directory*

### Command

```Bash
pwd
```

### Output

```Bash
/home/anurag/learning
```

## 2.3 List directory contents - `ls`

- `ls` command displays the current directory contents

### Command

```Bash
ls
ls /home
```

### Outputs

```Bash
linux-command-line  python

anurag
```


## 2.4 Changing directories - `cd`

- `cd` stands for *change directory*.

### Command

```Bash
cd /home/anurag/learning/python
pwd 
```

### Output

```Bash
/home/anurag/learning/python
```

- `cd` is a *shell built-in* command

### Command

```Bash
type cd
```

### Output

```Bash 
cd is a shell builtin
```


## 2.5 Absolute and relative paths
- **Absolute path** - specifies the location starting form the root directory `/`

```Bash
cd /home/anurag/learning/python/chapter_10_data
```

- **Relative path** - specifies location starting from you current working directory

```Bash
cd /home/anurag/learning/python

cd chapter_10_data
```

## 2.6 Special path symbols

|Symbol|	Meaning|
|---|-
|/ |	Root directory when leading a path|
|. |	Current directory|
|..|	Parent directory|
|~|	Your home directory when expanded by Bash|
|\- |	Previous working directory when used with cd|


## 2.7 Inportant facts about filenames

- **Hidden files** - Files and directories begining with a dot are conventionally hidden
- **Case sensitivity** - in ubuntu filesystem, `Stress.csv`, `stress.csv` and `STRESS.csv` are three distinct filenames.
- **File extensions** - Linux allows files without extensions. Extensions such as .py, .csv, .msh and .xdmf are useful naming conventions, and many applications rely on them. Renaming results.csv to results.txt does not convert its contents.

