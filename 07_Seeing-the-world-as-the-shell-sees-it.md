
# 07. Seeing the world as the shell sees it

## 7.1 What is expansion ?

- Expansion is the process through which Bash replaces certain expressions with their corresponding values before executing a command.

## 7.2 Pathname expansion

### Commands

```Bash
echo *
echo *.csv
echo r*
echo "*.csv"
```

### Outputs

![alt text](images/image-16.png)

## 7.3 Tilde expansion

- The tilde`~` represents your home directory when it occurs unquoted at the beginning of a shell word.


### Commands

```Bash
echo ~
echo ~/learning/python
echo "~"
```

### outputs

![alt text](images/image-17.png)
> Quoting prevents tilde expansion, therefore, `cd "~/learning/python"` doesn't work, whereas this `cd "$HOME/learning/python"` works. 


## 7.4 Arithmetic expansion

- General syntax `$((expression))`

Example 1 :

```bash
echo $((10 + 5))

echo $((10 - 5))

echo $((10 * 5))

echo $((10 / 3))

echo $((10 % 3))

echo $((2 ** 5))
```

![alt text](images/image-18.png)

Example 2 :

```Bash
nx=4
ny=2

echo $((nx * ny))

echo $(( (nx + 1) * (ny + 1) ))
```

![alt text](images/image-19.png)

## 7.5 Brace expansion

### Commands

```Bash
echo run_{1,2,3}
```

```bash
echo run_{1..5}
```

- Zero padding

```Bash
echo run_{001..005}
```

- Step size

```bash
echo mesh_{10..50..10}
```

- Multiple combinations


```Bash
echo {steel,aluminium}_{10,20,40}
```

- Creating multiple directories

```Bash
mkdir -p run_{01..03}/{mesh,results}
tree
```

### Outputs

```Bash
run_1 run_2 run_3
```

```Bash
run_1 run_2 run_3 run_4 run_5
```

```Bash
run_001 run_002 run_003 run_004 run_005
```

```bash
mesh_10 mesh_20 mesh_30 mesh_40 mesh_50
```

```bash
steel_10 steel_20 steel_40 aluminium_10 aluminium_20 aluminium_40
```

![alt text](images/image-20.png)


## 7.6 Parameter expansion
- Bash allows us to store information inside variables.

### Command

```Bash
material=steel

echo $material
```

### Output

```Bash
steel
```

### Existing environment variables

```bash
echo "$USER"     ---> anurag

echo "$HOME"     ---> /home/anurag

echo "$PWD"      ---> /tmp/linux-ch07.bJh5ak

echo "$SHELL"    ---> /bin/bash

echo "$PATH"     ---> /home/anurag/miniforge3/condabin:/home/anurag/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin:/snap/bin
```


## 7.7 Command substitution 

- General syntax `$(command)`

Example

### Command

```Bash
today=$(date +%F)

echo "$today"
```

### Output

```Bash
2026-12-26
```


## 7.8 Word splitting and quoting

```Bash
sample="trial 1.csv"
rows=$(tail -n +2 "$sample" | wc -l)
echo "$sample contains $rows data rows"
```

- Now suppose we try to use `cat` to showcase trial 1.csv

Incorrect :

```Bash
cat $sampleprintf '<%s>\n' $sample
```

> `cat` may see `trial` and `1.csv` as two different arguments

Correct :

```Bash
cat "$sample"
```

## 7.8 Single vs double quotes

### Commands

```Bash
material=steel
echo "Material is $material"
```

```Bash
echo 'Material is $material'
```

### Outputs

```Bash
Material is steel
```

```Bash
Material is $material
```


## 7.9 Escaping characters

- The backslash `\` can remove the special meaning of individual characters

### Commands

```Bash
echo "$USER"
```

```Bash
echo "\$USER"
```

### Outputs

```Bash
anurag
```

```Bash
$USER
```

|Sequence|Meaning|
|---|-
|\n|	Newline|
|\t|	Horizontal tab|
|\r|	Carriage return|
|\b|	Backspace|
|\a|	Alert|
|\\       |	Literal backslash
