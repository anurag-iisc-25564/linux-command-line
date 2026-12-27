# 08. Advanced keyboard shortcuts

## 8.1 What is Readline ?

- When you type a command, Bash uses a library called **GNU Readline** to provide interactive command-line editing functionality. Readline temporarily stores your typed command in a region of memory called a **line buffer**.

## 8.2 Cursor movement

- Type the following line in ubuntu terminal,without `Enter`

```Bash
echo steel aluminium titanium copper
```

- Now experiment with the following :

|Shortcut|	Operation|
|---|-
|Ctrl + A|	Beginning of line|
|Ctrl + E|	End of line|
|Ctrl + F|	Forward one character|
|Ctrl + B|	Backward one character|
|Alt + F|	Forward one word|
|Alt + B|	Backward one word|
| Ctrl + L |	Clear the visible terminal screen|


## 8.3 Modifying text 

|Shortcut|	Operation|
|---|-
|Ctrl + D|	Delete character under cursor|
|Ctrl + T|	Swap adjacent characters|
|Alt + T|	Swap adjacent words|
|Alt + L|	Convert remaining part of word to lowercase|
|Alt + U|	Convert remaining part of word to uppercase|
|Ctrl + _	|Undo an edit|

## 8.4 Cutting and pasting

- **Killing** - means cutting text
- **Yanking** - means restoring previously cut text
- **Kill ring** - is the memory structure that stores cut text.


|Shortcut|	Operation|
|---|-
|Ctrl + K|	Cut from cursor to end|
|Ctrl + U|	Cut from cursor to beginning|
|Alt + D|	Cut forward one word|
|Alt + Backspace|	Cut backward one word|
|Ctrl + Y|	Paste previously cut text|

-
