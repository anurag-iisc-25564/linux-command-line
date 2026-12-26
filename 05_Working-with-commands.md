# 05. Working with commands

## 5.1 What exactly is a command ?

- When you type a command into the terminal, it can belomnmg tp fpur main categories.
    1. **Executable** - These are external files containing executable instructions or scripts.
    2. **Shell Built-ins** - These commands are implemented by bash itself
    3. **Aliases** - An alias is a user defined abbreviation for a command or group of commands.
  4. **Shell functions** - Similar to Python functions, shell functions allow us to group instructions under a reusable name.
 

## 5.2 Identifying commands - `type`

### Commands

```Bash
type cd

type ls

type mv

type type
```

### Outputs

```Bash
cd is a shell builtin

ls is aliased to `ls --color=auto'

mv is hashed (/usr/bin/mv)

type is a shell builtin
```

- The `-a` option displays all matching definitions and executable locations Bash finds.

### Command

```Bash
type -a pwd
```

### Output

```Bash
pwd is a shell builtin
pwd is /usr/bin/pwd
pwd is /bin/pwd
```


## 5.3 Locating executable programs - `which`

### Commands

```Bash
which mv

which python3

which pwd

which cd
```


### Outputs

```Bash
/usr/bin/mv
/usr/bin/python3
/usr/bin/pwd
```

> `which cd` produces no output, because `cd` is a shell built-in and has no corresponding external executable.


## 5.4 Getting documentation - `help` and `--help`

- `help` for shell built-ins

### Command

```Bash
help cd
```

### Output

```Bash
cd: cd [-L|[-P [-e]]] [-@] [dir]
    Change the shell working directory.
    
    Change the current directory to DIR.  The default DIR is the value of the
    HOME shell variable. If DIR is "-", it is converted to $OLDPWD.
    
    The variable CDPATH defines the search path for the directory containing
    DIR.  Alternative directory names in CDPATH are separated by a colon (:).
    A null directory name is the same as the current directory.  If DIR begins
    with a slash (/), then CDPATH is not used.
    
    If the directory is not found, and the shell option `cdable_vars' is set,
    the word is assumed to be  a variable name.  If that variable has a value,
    its value is used for DIR.
    
    Options:
      -L	force symbolic links to be followed: resolve symbolic
    		links in DIR after processing instances of `..'
      -P	use the physical directory structure without following
    		symbolic links: resolve symbolic links in DIR before
    		processing instances of `..'
      -e	if the -P option is supplied, and the current working
    		directory cannot be determined successfully, exit with
    		a non-zero status
      -@	on systems that support it, present a file with extended
    		attributes as a directory containing the file attributes
    
    The default is to follow symbolic links, as if `-L' were specified.
    `..' is processed by removing the immediately previous pathname component
    back to a slash or the beginning of DIR.
    
    Exit Status:
    Returns 0 if the directory is changed, and if $PWD is set successfully when
    -P is used; non-zero otherwise.
```

### Command

```Bash
# For only the syntax

help -s cd
```

### Output 

```Bash
cd: cd [-L|[-P [-e]]] [-@] [dir]
```

- `--help` for external programs

### Command

```Bash
mkdir --help
```

### Output

```Bash
Create the given DIRECTORY(ies) if they do not exist

Usage: mkdir [OPTION]... DIRECTORY...

Arguments:
  <dirs>...  

Options:
  -m, --mode <mode>    set file mode (not implemented on windows)
  -p, --parents        make parent directories as needed
  -v, --verbose        print a message for each printed directory
  -Z                   set SELinux security context of each created directory to the default type
      --context <CTX>  like -Z, or if CTX is specified then set the SELinux or SMACK security context to CTX
  -h, --help           Print help
  -V, --version        Print version

Each MODE is of the form [ugoa]*([-+=]([rwxXst]*|[ugo]))+|[-+=]?[0-7]+.
```


- `man` provides **manual** 

### Command

```Bash
man mv
```

![alt text](images/image-9.png)


## 5.5 Discovering commands - `whatis` and `apropos`

- `whatis` - Suppose you know the command name but have forgotten its purpose.

### Commands

```Bash
whatis mv

whatis cp

whatis ls
```

### Outputs

```Bash
mv (1)               - move (rename) files
cp (1)               - copy files and directories
ls (1)               - List directory contents. Ignore files and directories starting with a '.' by default
```

- `apropos`-  Suppose you know what you want to accomplish but don't know the command name.

### Commands

```Bash
apropos "list directory"
apropos "space usage"
apropos "memory usage"
```

### Outputs

![alt text](images/image-10.png)
## 5.6 Additional documentation - `info`

### Command

```Bash
info coreutils
```


### Output
![alt text](images/image-11.png)

|Key|	Operation|
|---|--
|n	|Next topic|
|p	|Previous topic|
|Enter|	Follow a link|
|u	|Parent topic|
|q	|Quit|


## 5.7 Executing multiple commands on one line

### Commands

```Bash
cd /usr; ls; cd -
```

### Outputs

```Bash
bin  games  include  lib  lib64  libexec  local  sbin  share  src
/tmp/linux-ch04.VSJymV
```

- Three operations happen sequentially
- Difference between `&&`and `;` is that, in the later, second command runs even if the first fails, whereas in the former, second command runs even if the first fails.
 


## 5.8 Creating you own commands - `alias`

- The general syntax is `alias name='command'`

### Command

```Bash

# Checking whether the desired name is already occupied

type ch5runs

alias ch5runs='ls -lhS ~/learning/python/chapter_10_data'

ch5runs

# Now verify the alias

type ch5runs
```

### Output

```Bash
bash: type: ch5runs: not found


total 12K
-rw-rw-r-- 1 anurag anurag 249 Dec 26 10:42 config.json
-rw-rw-r-- 1 anurag anurag  81 Dec 26 10:36 results.csv
-rw-rw-r-- 1 anurag anurag  54 Dec 26 10:34 results.txt

ch5runs is aliased to `ls -lhS ~/learning/python/chapter_10_data'
```

> `alias` is used to  display all currently defined aliases
> `unalias ch5runs` can be used to undo the effect of aliasing.








## 