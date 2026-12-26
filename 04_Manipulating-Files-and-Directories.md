# 04. Manipulating Files and Directories

## 4.1 Creating directories - `mkdir`

### Command 

```Bash
# Create a practice environment
cd "$(mktemp -d /tmp/linux-ch04.XXXXXX)"

pwd
```

### Output

```Bash
/tmp/linux-ch04.VSJymV
```

### Command 

```Bash
mkdir runs archive  # Created two directories named runs and archive
mkdir -p simulation/mesh/geometry   # Created nested directories 
tree
```

- `-p` option creates any missing parent directories

### Output 

![alt text](images/image-7.png)

## 4.2 Copying files - `cp`
- General syntax is `cp source destination`


### Command

```Bash
cp -v ~/learning/python/chapter_10_data/results.csv .
```

### Output

```Bash
'/home/anurag/learning/python/chapter_10_data/results.csv' -> './results.csv'
```

- `-v` options displays what operation was performed
- Now create three copies :

### Command

```Bash
cp results.csv run_1.csv

cp results.csv run_2.csv

cp results.csv run_10.csv

ls -li
```

### Output

```Bash
total 16
4311 drwxrwxr-x 2 anurag anurag 40 Dec 26 14:58 archive
4315 -rw-rw-r-- 1 anurag anurag 81 Dec 26 15:02 results.csv
4316 -rw-rw-r-- 1 anurag anurag 81 Dec 26 15:05 run_1.csv
4318 -rw-rw-r-- 1 anurag anurag 81 Dec 26 15:05 run_10.csv
4317 -rw-rw-r-- 1 anurag anurag 81 Dec 26 15:05 run_2.csv
4310 drwxrwxr-x 2 anurag anurag 40 Dec 26 14:58 runs
4312 drwxrwxr-x 3 anurag anurag 60 Dec 26 15:01 simulation
```

- Important `cp` options

|Option|	Meaning|
|---|-
|-i	|Ask before overwriting|
|-v	|Display operations|
|-r	|Copy directories recursively|
|-u|	Copy missing files or newer source files|
|-a	|Archive mode, preserving attributes where possible|


## 4.3 Wildcards - Globbing

- Bash allows us to select filenames using patterns called **wildcards.**

- The process of expanding these patterns into matching filenames is called **globbing.**

| Wildcard|	Meaning|
|---|-
|*	|Zero or more characters|
|?|	Exactly one character|
|[abc]|	Exactly one of the specified characters|
|[!abc]	|Exactly one character excluding those specified|
|[[:digit:]]	|Exactly one digit|
|[[:alpha:]]	|Exactly one alphabetic character|
|[[:alnum:]]|	Exactly one alphanumeric character|
|[[:upper:]]|	Exactly one uppercase letter|
|[[:lower:]]|	Exactly one lowercase letter|

### Commands

```Bash
ls *.csv
ls run_*.csv
ls run_?.csv
```

### Outputs

```Bash
results.csv  run_1.csv  run_10.csv  run_2.csv
run_1.csv  run_10.csv  run_2.csv
run_1.csv  run_2.csv
```


## 4.4 Moving and renaming - `mv`

- The `mv` command performs two operations depending on its destination.

### Commands

 ```Bash

# Moving files

mv -iv run_*.csv runs/

ls runs


# Renaming files

mv -iv runs/run_10.csv runs/final.csv

ls runs


# Copying directories recursively

cp -rv runs archive/

tree

 ```

### Outputs

![alt text](images/image-8.png)
## 4.4 Creating links - `ln`

> Create a copy, hard link and symbolic link

### Commands

```Bash
cp results.csv copy.csv

ln results.csv hard.csv

ln -s results.csv soft.csv

ls -li *.csv
```


### Outputs

```Bash
4355 -rw-rw-r-- 1 anurag anurag 81 Dec 26 16:08 copy.csv
4315 -rw-rw-r-- 2 anurag anurag 81 Dec 26 15:02 hard.csv
4315 -rw-rw-r-- 2 anurag anurag 81 Dec 26 15:02 results.csv
4356 lrwxrwxrwx 1 anurag anurag 11 Dec 26 16:08 soft.csv -> results.csv
```

## 4.5 Removing files - `rm`

- `rm` removes directory entries.

|Option	|Meaning|
|---|-
|-i|	Ask for confirmation|
|-r|	Remove recursively|
|-v|	Display operations|
|-f|	Suppress prompts and ignore missing files|


