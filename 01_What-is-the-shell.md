# 01. What Is the Shell ?  

## 1.1 Understanding the shell

- User --> Terminal --> Shell --> Linux Kernel  
- **Terminal** - A program providing a text-based interface through which you interact with a shell.
- **Shell** - A command interpreter that reads, understands and executes your commands.
- **Bash** - Bash stands for *Bourne Again Shell*. It is a widely used Linux shell.
- **Kernel** - The central component of the operating system responsible for managing hardware and system resources.

### Command

```Bash
echo "$SHELL"
```

- `echo` displays its arguments, while `$SHELL` retrieves the value of the **SHELL** environment variable.

### Output

```Bash
\bin\bash
```

## 1.2 How commands are executed

- Under the hood, Bash typically performs the following operations :
  1. Reads your input
  2. Parses the command
  3. Located the `date` executable
  4. Launches a process to execute it
  5. The program retrieves and displays the system time
  6. The program terminates and Bash displays the prompt again

### Command 

```Bash
date
```

### Output

```Bash
Sat Dec 26 11:42:58 AM IST 2026
```

## 1.3 Command history and editing

|Shortcut	|Purpose|
|---|---|
|↑	|Previous command|
|↓	|Next command|
|← / →	|Move cursor|
|Ctrl + A	|Beginning of command|
|Ctrl + E	|End of command|
|Ctrl + C	|Interrupt foreground command|
|Ctrl + Shift + C	|Copy selected text|
|Ctrl + Shift + V	|Paste text|
|Ctrl + L	|Clear the visible terminal screen|


## 1.4 Basic system commands
### Commands (one line at a time)

```Bash
date +%F   # Prints date in another format
cal        # Shows calender of current month
df -h      # Shows disk usage
df -h .    # disk usage for the current working directory
free -h    # display memory usage
exit       # ending the terminal
```

### Outputs

```Bash
2026-12-26


   December 2026      
Su Mo Tu We Th Fr Sa  
       1  2  3  4  5  
 6  7  8  9 10 11 12  
13 14 15 16 17 18 19  
20 21 22 23 24 25 26  
27 28 29 30 31        


Filesystem      Size  Used Avail Use% Mounted on
tmpfs           3.0G  3.0M  3.0G   1% /run
/dev/nvme0n1p2  937G  307G  583G  35% /
tmpfs           7.5G   46M  7.4G   1% /dev/shm
efivarfs        268K  169K   95K  65% /sys/firmware/efi/efivars
none            1.0M     0  1.0M   0% /run/credentials/systemd-journald.service
none            1.0M     0  1.0M   0% /run/credentials/systemd-resolved.service
tmpfs           7.5G   18M  7.4G   1% /tmp
/dev/nvme0n1p1  1.1G   15M  1.1G   2% /boot/efi
tmpfs           1.5G  4.1M  1.5G   1% /run/user/1000
     
                      
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p2  937G  307G  583G  35% /


               total        used        free      shared  buff/cache   available
Mem:            14Gi       4.6Gi       4.5Gi       538Mi       6.5Gi        10Gi
Swap:          4.0Gi          0B       4.0Gi

```




