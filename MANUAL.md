# File Splitter — User's Manual

File Splitter divides one text file into smaller text files. Each new file
holds a chosen number of lines.

## Window layout

The window has three rows and a status bar:

- **Input File** — the text file to split. Type the path, or press
  **Browse...** to select it.
- **Output Dir** — the folder for the new files. Type the path, or press
  **Browse...** to select it. If you leave this field empty, the program
  writes the new files into the folder of the input file.
- **Output File** — the start of the new file names. The default is `out1`.
- **Lines** — how many lines each new file gets. The default is `100`.
- **Run** — starts the split.

## How to split a file

1. Put the input file path in **Input File**.
2. Put the output folder in **Output Dir**. Leave it empty to use the input
   file's folder.
3. Type a name in **Output File**, or keep `out1`.
4. Type the number of lines in **Lines**, or keep `100`.
5. Press **Run**.

The program writes files with this name pattern:

```
<Output Dir>/<Output File>_<number>.txt
```

For example, with the output folder `/boot/home/out`, the output file name
`out1` and 100 lines, the program writes:

```
/boot/home/out/out1_1.txt
/boot/home/out/out1_2.txt
/boot/home/out/out1_3.txt
...
```

The number starts at 1 and goes up by one for each file. The last file can
hold fewer lines than the **Lines** value. The program does not add a final
newline at the end of each file. If the input file is empty, the program
creates no output file.

When the work is done, the status bar shows:

```
[Splitting Finished]
```

## Keyboard shortcuts

| Key  | Action              |
|------|---------------------|
| F2   | Browse output folder |
| F3   | Browse input file    |
| F5   | Run                  |
| Esc  | Close the window     |

## Limits and notes

- **Lines must be 1 or more.** If you set 0 or a non-number, the program
  loops and creates empty files without end. Close the window to stop it.
- The input file must be a plain text file.
- If the program cannot open the input file or an output file, it writes
  `cannot open file` to the terminal and stops. The window does not show
  this error.
- The program does not ask before it overwrites an existing output file.
- The program does not create the output folder. Make the folder first.
