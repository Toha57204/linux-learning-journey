# 🐧 Day 01 — Linux Basics & The Linux Shell

**Date:** 9 August 2026

Today I studied Linux fundamentals and started learning how the Linux shell works.

I also practiced shell commands, command history, command-line editing, wildcards, filename expansion, quoting, escaping characters, and brace expansion.

---

# 1. Linux GUI vs CLI

Linux can be controlled using a graphical interface or a command-line interface.

## GUI

GUI means:

**Graphical User Interface**

It allows users to interact with Linux using:

- Windows
- Icons
- Menus
- Buttons
- Mouse

Examples of Linux desktop environments include:

- GNOME
- KDE
- Xfce

---

## CLI

CLI means:

**Command Line Interface**

Instead of clicking icons, commands are typed into a terminal.

Example:

```bash
ls
```

This displays files and directories.

Another example:

```bash
cd Downloads
```

This changes the current directory to `Downloads`.

---

# 2. Logging Into Linux

Linux supports multiple users.

A user normally logs in using:

```text
Username
Password
```

A Linux terminal prompt may look similar to:

```bash
toha@kali:~$
```

This contains useful information:

```text
toha  = username
kali  = hostname/computer name
~     = home directory
$     = normal user
```

The root/administrator account commonly uses:

```text
#
```

instead of:

```text
$
```

---

# 3. Logging Out

A shell session can be ended using:

```bash
logout
```

or:

```bash
exit
```

---

# 4. Linux Desktop Environments

Some common Linux desktop environments are:

```text
GNOME
KDE
Xfce
```

Different desktop environments can provide different:

- Application menus
- Icons
- Themes
- File managers
- Settings
- Window designs

The desktop environment changes how Linux looks graphically, but the underlying Linux operating system remains Linux.

---

# 5. Linux Software Repositories

Linux distributions normally provide software through repositories.

A repository is a collection of software packages that can be downloaded and installed.

On Debian-based Linux distributions, packages can be managed using `apt`.

Example:

```bash
sudo apt update
```

Then software can be installed using:

```bash
sudo apt install package-name
```

Example:

```bash
sudo apt install tree
```

---

# 6. The Linux Shell

The shell is a program that interprets commands entered by the user.

The basic idea is:

```text
User
 ↓
Shell
 ↓
Linux
 ↓
Result
```

Examples of Linux shells include:

```text
Bash
Zsh
Ksh
Tcsh
```

I am mainly learning Bash concepts.

---

# 7. Linux Command Structure

Linux commands commonly follow:

```text
command option argument
```

Example:

```bash
ls -l /home
```

Breakdown:

```text
ls       = command
-l       = option
/home    = argument
```

The command tells Linux what to do.

The option modifies how the command works.

The argument tells the command what it should operate on.

---

# 8. Running Commands

A simple command:

```bash
date
```

displays the current date and time.

Another example:

```bash
ls
```

lists directory contents.

---

# 9. Running Multiple Commands

Multiple commands can be entered on the same line.

Example:

```bash
date ; ls
```

The semicolon separates the commands.

Both commands are executed one after another.

---

## Using `&&`

Another useful operator is:

```bash
&&
```

Example:

```bash
mkdir test && cd test
```

This means:

> Run `cd test` only if `mkdir test` succeeds.

---

# 10. Command-Line Editing

Bash allows commands to be edited without deleting the entire command.

Useful keyboard shortcuts include:

```text
Ctrl + A    Move to beginning of line

Ctrl + E    Move to end of line

Ctrl + B    Move backward one character

Ctrl + F    Move forward one character

Alt + B     Move backward one word

Alt + F     Move forward one word

Ctrl + D    Delete a character

Ctrl + U    Delete from cursor to beginning

Ctrl + K    Delete from cursor to end

Ctrl + W    Delete previous word
```

The arrow keys can also be used to move around the command line.

---

# 11. Tab Completion

Bash can automatically complete command names and filenames.

For example, suppose I have:

```text
Documents
Downloads
Desktop
```

I could type:

```bash
cd Doc
```

and press:

```text
TAB
```

Bash may automatically complete:

```bash
cd Documents
```

Tab completion saves time and can prevent typing errors.

---

# 12. Command History

Bash keeps a history of commands that were previously executed.

To display command history:

```bash
history
```

Example output:

```text
1  pwd
2  ls
3  cd Documents
4  mkdir test
5  history
```

The Up Arrow and Down Arrow keys can also be used to browse previous commands.

---

# 13. Repeating the Previous Command

The following command:

```bash
!!
```

runs the previous command again.

For example:

```bash
apt update
```

If administrator permissions were required, I could potentially use:

```bash
sudo !!
```

This repeats the previous command with `sudo`.

---

# 14. Running Commands Using History Numbers

If history contains:

```text
1 pwd
2 ls
3 date
4 mkdir test
```

I can execute command number 3 using:

```bash
!3
```

---

# 15. Running a Previous Command by Name

For example:

```bash
!ls
```

runs the most recent history entry beginning with `ls`.

---

# 16. Bash History Variables

Bash uses variables to manage command history.

One variable is:

```bash
HISTFILE
```

I can display it using:

```bash
echo $HISTFILE
```

It commonly refers to the file where Bash history is stored.

Another variable is:

```bash
HISTSIZE
```

It controls how many commands Bash keeps in its history list.

I can check it with:

```bash
echo $HISTSIZE
```

---

# 17. Filename Expansion

The Linux shell supports filename expansion, often called **globbing**.

Important wildcard characters include:

```text
*
?
[]
```

These allow groups of filenames to be matched without typing every filename individually.

---

# 18. `*` Wildcard

The asterisk:

```text
*
```

matches zero or more characters.

Suppose I have:

```text
doc1
doc2
document
mydoc
```

Running:

```bash
ls doc*
```

could match:

```text
doc1
doc2
document
```

because they all start with `doc`.

---

Another example:

```bash
ls *.txt
```

matches files ending in:

```text
.txt
```

such as:

```text
notes.txt
report.txt
linux.txt
```

---

# 19. `?` Wildcard

The question mark:

```text
?
```

matches exactly **one character**.

Example:

```bash
ls doc?
```

Possible matches:

```text
doc1
doc2
docA
```

But it would not match:

```text
document
```

because there are several characters after `doc`.

---

# 20. Character Matching with `[ ]`

Square brackets can specify particular characters.

Example:

```bash
ls doc[1A]
```

Possible matches:

```text
doc1
docA
```

It would not match:

```text
doc2
docB
```

---

# 21. Character Ranges

Ranges can also be placed inside square brackets.

Example:

```bash
ls doc[1-3]
```

Possible matches:

```text
doc1
doc2
doc3
```

Another example:

```bash
ls doc[B-E]
```

Possible matches:

```text
docB
docC
docD
docE
```

---

# 22. Combining Wildcards

Different wildcard patterns can be combined.

Example:

```bash
ls *.[co]
```

This can match files ending in either:

```text
.c
```

or:

```text
.o
```

Example:

```text
main.c
main.o
calc.c
```

---

# 23. Escaping Special Characters

Some characters have special meanings to the Linux shell.

A backslash:

```text
\
```

can remove the special meaning of the next character.

Suppose a filename is literally:

```text
answers?
```

Normally `?` acts as a wildcard.

To treat it as part of the actual filename:

```bash
ls answers\?
```

The backslash tells the shell to treat `?` as a normal character.

---

# 24. Using Quotes

Quotes can also prevent the shell from interpreting special characters.

Example:

```bash
ls "answers?"
```

Here `?` is treated as part of the filename.

---

# 25. Spaces in Filenames

Suppose a directory is called:

```text
My Documents
```

This would cause a problem:

```bash
ls My Documents
```

because the shell sees:

```text
My
```

and:

```text
Documents
```

as separate arguments.

One solution is escaping the space:

```bash
ls My\ Documents
```

Another solution is using quotes:

```bash
ls "My Documents"
```

Both refer to the same directory.

---

# 26. Brace Expansion `{ }`

Brace expansion generates multiple pieces of text.

Example:

```bash
echo doc{ument,final,draft}
```

The shell generates:

```text
document
docfinal
docdraft
```

This is different from wildcards.

Wildcards normally match existing filenames.

Brace expansion generates text whether the files already exist or not.

---

# 27. Creating Multiple Directories

Brace expansion can make commands much shorter.

Instead of:

```bash
mkdir fallreport
mkdir winterreport
mkdir springreport
```

I can write:

```bash
mkdir {fall,winter,spring}report
```

This creates:

```text
fallreport
winterreport
springreport
```

---

# 28. Commands Practiced

Today I practiced or studied commands including:

```bash
pwd
ls
ls -l
cd
mkdir
touch
date
echo
history
exit
logout
```

I also practiced patterns such as:

```bash
ls *
ls *.txt
ls doc?
ls doc[1A]
ls doc[1-3]
ls doc[B-E]
ls *.[co]
```

---

# 29. Escaping and Quoting Practice

```bash
ls answers\?
ls "answers?"
ls My\ Documents
ls "My Documents"
```

---

# 30. Brace Expansion Practice

```bash
echo doc{ument,final,draft}
```

and:

```bash
mkdir {fall,winter,spring}report
```

---

# 🧪 Practice Lab

I can create a small directory for practicing what I learned:

```bash
mkdir linux-practice
cd linux-practice
```

Create several files:

```bash
touch doc1 doc2 doc3 docA docB
```

Create some source-style files:

```bash
touch main.c calc.c main.o
```

Create a directory containing a space:

```bash
mkdir "My Documents"
```

Then test wildcard matching:

```bash
ls doc?
```

```bash
ls doc[1-3]
```

```bash
ls doc[A-B]
```

```bash
ls *.[co]
```

Create several directories using brace expansion:

```bash
mkdir {fall,winter,spring}report
```

Then check the results:

```bash
ls
```

---

# ✅ What I Learned Today

Today I learned the foundations of working with the Linux shell.

I now understand:

- The difference between GUI and CLI
- What a Linux shell does
- Basic Bash concepts
- Commands, options, and arguments
- Command-line editing
- Tab completion
- Command history
- History expansion
- Wildcards
- Filename expansion
- Character matching
- Character ranges
- Escaping special characters
- Quoting filenames
- Working with spaces in filenames
- Brace expansion

---

# 🚀 Next Steps

Next I plan to continue learning Linux topics such as:

- Linux filesystem structure
- Files and directories
- File management
- Pipes
- Input/output redirection
- File permissions
- Users and groups
- Processes
- Linux networking

---

**Day 01 complete. 🐧**
