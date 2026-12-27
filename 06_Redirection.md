# 06. Redirection

## 6.1 Standard input, output and error.

- Whenever a program runs, it normally has three standard communication channels called streams.

![alt text](images/image-12.png)


## 6.2 Redirecting standard output - `>`
### Command

```Bash
echo "Simulation started" > status.txt
cat status.txt

echo "Simulation completed" > status.txt
cat status.txt
```


### Output

```Bash
Simulation started

Simulation completed
```

## 6.3 Appending output - `>>`

## Command

```Bash
echo "Results saved" >> status.txt
cat status.txt
```

## Output

```Bash
Simulation completed
Results saved
```

## 6.4 Redirecting standard input
- First lets create a simple simulation log.

```Bash
cat > solver.log
```

- The terminal will wait for input. write following lines , followed bt enter and `Ctrl` + `D`

```txt
START
WARNING Small element
Iteration 1 residual 0.08
WARNING Distorted element
WARNING Small element
```

- Now append 

```Bash
echo "CONVERGED" >> solver.log
```

- Now we can pass the file as input to the `cat` command

```Bash
cat < solver.log
```

## 6.5 Redirecting standard error - `2>`

- Lets deliberatley generate an error

```Bash
cat results.csv missing.csv > data.txt
```

- Since `missing.csv` doesn't exist, terminal shows an error but it is not recorded

### Command

```Bash
cat results.csv missing.csv > data.txt 2> errors.log

# verify

cat data.txt

cat errors.log
```

### output

```Bash

Node,Displacement,Stress
101,0.0,120
102,0.12,250
103,0.25,310
104,0.38,180

cat: missing.csv: No such file or directory
```


- Combining both streams

> `cat results.csv missing.csv > combined.log 2>&1` ---> `2>&1` directs standard error to the current destination of standard output.

|Operator|	Purpose|
|---|-|
|2>>|	Append errors|
|&>|	Redirect both streams in Bash|
|&>>	|Append both streams in Bash|
|2> /dev/null |	Discard error messages|

> `/dev/null` is a special device that discards everything written into it.

## 6.6 Pipes - `|`

- A pipe connects the standard output of one command to the standard input of another.

### Command

```Bash
ls /usr/bin | less
```

- opens the output of first command with `less`.

## 6.7 Filtering and processing data

- `grep` - Search for matching files

### Command

```Bash
grep WARNING solver.log
```

### Output

```Bash
WARNING Small element
WARNING Distorted element
WARNING Small element
```

|Option	|Purpose|
|---|--|
|-i|	Ignore case|
|-v|	Display non-matching lines|
|-n|	Display line numbers|
|-c|	Count matching lines|


- `sort` and `uniq`

```Bash
grep WARNING solver.log | sort
grep WARNING solver.log | sort | uniq -c
```


![alt text](images/image-14.png)


- `wc`- count lines, words and bytes

```Bash
wc solver.log
wc -l solver.log
wc -l < solver.log
```

![alt text](images/image-15.png)

- `head` and `tail`

### Commands

```Bash
head -n 2 solver.log
```

```Bash
tail -n 2 solver.log
```

### Outputs

```Bash
START
WARNING Small element
```

```Bash

CONVERGED
```

> `tail -f solver.log` - it continues waiting for newly appended lines. Press `Ctrl` + `C` 

- `tee` - display and save simultaneously 

```Bash
grep WARNING solver.log | sort | uniq -c | tee counts.txt
```

