# Welcome to the Command-Line-Notes wiki!
This repo is for storing my notes about the Linux command line for quick reference and revisitation of topics and concepts learnt.  
  
**Table of Contents**  

1 [What Exactly is The Shell?](#what-exactly-is-the-shell)  
2 [Moving around using the Command Line](#moving-around-using-the-command-line)  
3 [File and Directory Manipulation](#file-and-directory-manipulation)  
4 [Types of Commands and Learning about them](#types-of-commands-and-learning-about-them)  
5 [Creating aliases](#creating-aliases)  
6 [Input Output Redirection](#input-output-redirection)  
7 [Using Wildcards or Globbing and Pathname expansion](#using-wildcards-or-globbing-and-pathname-expansion)  
8 [Arithmetic Expansion](#arithmetic-expansion)  
9 [Brace Expansion](#brace-expansion)  
10 [Parameter Expansion](#parameter-expansion)  
11 [Command Substitution](#command-substitution)  
12 [Quoting](#quoting)  
13 [Double Quotes](#double-quotes)  
14 [Single Quotes](#single-quotes)  
15 [Escaping Characters](#escaping-characters)  
16 [The Environment](#the-environment)  
17 [Regular Expressions](#regular-expressions)  
18 [File Search](#file-search)  
19 [Networking](#networking)  
20 [Shell Scripting Basics](#shell-scripting-basics)

## What Exactly is The Shell?
* Command line really refers to the shell.  
* The _shell_ is a program that takes keyboard commands and passes them to the OS to carry out. 
    * Coz, really if you think about it it's the OS that is carrying out all the commands that you pass through the shell/terminal emulator or through the GUI of any other app that you're running. The OS is creating processes and running apps/programs based on your shell commands or clicks through the GUI of apps that live on your computer.
* When using GUIs, need another program to interact with the shell, this is called a _terminal emulator_, e.g iTerm.
* _shell prompt_ is the thing you see in your terminal emulator when the shell is ready to accept user input. This is the _username@machinename_ followed by the current directory and the _$_ sign.
* If you see the _#_ sign, it means you're logged in a superuser or the terminal emulator you selected provides superuser privileges.
    * It's not just the _$_ or _#_ sign but the entire thing which is referred to as the prompt string.
    * The prompt string can be modified because it's just another environment variable stored in "PS1" or prompt string 1. Example:
    * `echo $PS1 ` 
    * `\u:\w $ `
    * There are a number of ways in which the prompt string can be modified and configured. You also can have different prompt strings based on different directories etc. through an if statement or some other structure in your .bash_profile or some other shell script.
    * Most common customization may be changing the color of the prompt string.
* _**Commands**:_ `date`, `cal`, `df` (shows free space on disk drives), _free_ (shows amount of free memory), _exit_ (to close terminal emulator)
* _Virtual terminal_ or _virtual consoles_ are the terminal sessions running behind the GUI. _What do these do?_

## Moving around using the Command Line
* Linux has a _hierarchical directory structure_ and everything in Linux is a file.
* _Absolute pathnames_ vs _Relative pathnames_
* Shortcuts with _cd_: `cd` (get you to home dir), `cd -` (get you to previous dir), `cd ~username` (get you to home dir of username)
* Filenames that start with a dot are hidden shown by `ls -a`.
* Filenames like commands in Linux are case sensitive.
* No concept of file extensions. If you want to know what the file type really is use the `file` command.
* Don't use spaces in a file name. It's supported but it's a pain.
* _Commands_: `ls`, `pwd`, `cd`, `file`, `less`
* _**Options and Arguments**_, Most cmds look like this: `command -options argument`, (none or one or more options. same with arguments) where _options_ modify the behavior of the commands and _arguments_ are the items upon which the command acts.
    * Options -- short options preceded by single dash and one character. long options preceded by 2 dashes and a word.
* Useful options of `ls`: `-h`, `-r`, `-S`, `-t`, `-d`(along with l to see details only of dir and not its contents).
* `ls -l` output
    * `-rw-r-r` access rights of file, first `-` indicates it's a file, if `d` then dir. user, group, other;
    * `1` Number of hard links of file
    * `username` file's owner
    * `group owner`
    * `30` file size in bytes
    * `date and time` of file's last modification
    * `file name`
* Common directories of a Linux system:
    * `/` root dir
    * `/bin` has binaries for system to boot and run
    * `/boot` has the kernel, initial RAM disk image (drivers needed for boot time), and boot loader. `/boot/vmlinuz` is the linux kernel, `/boot/grub/grub.conf or menu.lst` to configure boot loader.
    * `/dev` has _device nodes_, all devices represented as files. Linux maintains a list of all devices it understands here.
    * `/etc` has all system wide config files. Also has shell scripts that start each of the system services at boot time. `/etc/crontab` defines when automated jobs run, `/etc/fstab/` table of storage devices and their mount points. `/etc/passwd` list of user accounts.
    * `/home` each user their own dir in home. normal users can write only in their `/home/username` dir.
    * `/lib` had shared files used by core system programs. ~ to DLLs in Windows.
    * `/lost+found` used in case of partial recovery from a filesystem corruption. remains empty unless something bad has happened.
    * `/media` on modern linux distros mount points for removable media like USBs, CDs etc. that are mounted automatically on insertion.
    * `/mnt` on older linx distros same as the one above
    * `/opt` to install optional s/w. 3rd part apps.
    * `/proc` virtual filesystem maintained by linux kernel
    * `/root` home dir for root accnt
    * `/sbin` "system" binaries. perform vital tasks reserved for superuser.
    * `/tmp` temporary storage
    * `/usr` unix system routines. likely largest dir has all program and support files used by regular users.
    * `/usr/bin` has executables installed by your distro. lots of programs.
    * `/usr/lib` shared libs for programs in `/usr/bin`
    * `/usr/local`  for programs not default with the distro but intended for system wide use. programs compiled from source in `/usr/local/bin`. empty till sys admin puts something in it.
    * `/usr/sbin` more sys admin programs
    * `/usr/share` shared data used by programs in `/usr/bin`. things like default config files, icons, screen background, sound files etc.
    * `/usr/share/doc` doc files by package
    * `/var` apart from `/tmp` and `/home` other dirs are fairly static. this is where data that is likely to change is stored. databases, spool files, user mail etc are under this tree.
    * `/var/log` log of system activity. `/var/log/message` most useful (why?)

## File and Directory Manipulation
* `cp` some useful options:
    * `-a --archive` Cp all files, dirs and preserve original attributes including ownership and permissions. otherwise the attributes are changes to the user performing the cp operation.
    * `-u --update` copy only those files that don't exist or are newer than the existing corresponding files at the destination.
    * `-i --interactive`, `-r --recursive`, `-v --verbose`
* `mv`:
    * `-i` if not specified overwrite, else ask before overwriting existing file.
    * `-u` same as for cp
* `rm`:
    * **Be careful** check with ls before doing rm.
    * Make sure no unintended spaces when using wildcards. `rm * .html` will remove all files in the dir and not just the `.html` files you wanted to remove.
    * `-f --force` ignore non existent file and do not prompt. overrides `-i`.
* Links of two types: _soft links_ or _sym links_ and _hard links_.
* Creating soft link: `ln -s item link` _item_ is the file or dir for which the link is being created.
* Creating hard link: `ln file link`. Default, every file has one hard link that gives it it's name. 
    * Hard links can be created only for files and not dirs
    * Cannot reference file outside own filesystem (physical device). Means can't ref file that's on a different disk partition (partition being a separate hard disk).
    * Hard link indistinguishable from the file itself.
    * So how do I tell what's the hard link and the actual file itself if I want to remove all hard links except the default? Don't think you really can tell the difference between the actual file and it's additional hard links.
    * So, in view of the above using hard links is really not recommended and no body uses it as much.
    * Use `ls -li` where `-i` is the _inode_ option that shows the inode of the files to identify hard links of a file. If the inodes of 2 files are the same then they are hard links to the same file.
* Think of a File consisting of two parts: 1. Data and 2. File name. Data is stored in a chain of memory blocks on the hard disk and uid is assigned to this chain called the _inode_. A new hard link is a copy of the file name part of the file and this new copy is associated the same inode so that it can point to the same data part of the file. So, using the `-i` tells us which filenames share the same inode and are therefore point to the same data.
* _Commands_: `cp`, `mv`, `rm`, `ln -s`, `mkdir`

## Types of Commands and Learning about them
* Commands of four types:
    1 **An executable program**: Like files in `/usr/bin`. Includes compiled binaries (C, C++, Java), programs in scripting languages - python, ruby, perl etc.
    2. **A command built into the shell itself** Called _shell buitins_ e.g: `cd` 
    3. **A shell function** Shell scripts incorporated into the environment.
    4. **An alias** Alias to other commands
* `type`: tells what type of cmd from the above list it is.
* `which`: tells exact location of given executable. doesn't work for builtins or aliases.
* Documentation commands:
    *`help`: help for shell builtins. `--help` option for programs.
    * `man`. Is divided into sections, we usually use it for user commands but, also provides info about APIs for kernel sys calls, device nodes and drivers, file formats, sys admin etc. 
        * Search for man page sections
        * `man section search_term` `man 5 passwd` will diplay file format of `/etc/passwd` file.
    * `apropos` show cmds with search word
    * `whatis` brief description of command
    * `info` show info entry of program
* _Commands_: `type`, `which`, `help`, `man`, `apropos`, `whatis`, `info`, `alias`

## Creating aliases
* Can put more than one command on the same line by separating with semicolons.
    * `command1; command2; command3; command4 ...`
* Structure of alias cmd: `alias name='string'`. No whitespace allowed around "=".
    * `alias foobar='ls -l /etc/passwd; grep username'`
    * removing alias: `unalias foobar`
    * checking `type foobar`
* List all aliases by typing `alias`
* To persist your alias, add the alias definition to your .bash_profile.

## Input Output Redirection
* Ability to redirect I/O of commands and files to combine multiple commands and form powerful pipelines.
* Standard input, output and error
* Cmds we've come across so far produce output of some kind. 
    * This output consists of two types
        * First, the program's results
        * Second, status and error msgs that tell how the program is doing
* Since in Linux everything is a file, programs such as `ls` are actually sending their output to a special file called _standard output_ or _stdout_ and their status msgs to another file called `standard error` or `stderr`.
* Both standard out and standard error are linked to the screen and not saved to disk by default.
* Many programs take input from another special file or facility called _standard input_ or _stdin_ and this is by default attached to the keyboard.
* I/O redirection allows changing where output goes and where input comes from.
* `>` overwrite or create file. redirect o/p or redirecting standard out. Using these redirection operators we can change where stdout writes to, by default it writes to screen but with the redirection operator we're making the stdout write to a file.  
* `>>` redirect o/p append to file
* To redirect standard error we must use it's _file descriptor_.
    * Program can produce o/p on any of several numbered file streams.
    * We refer to the first three of these file streams as stdin, stdout and stderr
    * While the shell refers to them internally as file descriptors _0_, _1_ and _2_.
    * Shell provides notation for redirecting file streams using file descriptors.
    * E.g for std error: `ls -l /etc/passwd 2> error.txt`
* Redirecting both stdout and stderr to same file:
    * Old way works in older bash versions: `ls -l /etc/passwd > output.txt 2>&1` Order of the two redirectons matters 
    * In above we redirect stdout to file output.txt and then redirect file descriptor 2 to file desrciptor 1
    * New way `ls -l /etc/passwd &> output.txt`
* Disposing off unwanted o/p, suppressing error msgs: to `/dev/null`
    * `ls -l /etc/passwd 2> /dev/null`
* `cat` concatenate files
    * To join multiple files together
    * just `cat` reads from stdin and standin is connected to keyboard so, can use cat to create short text files.
        * `cat > example.txt`
        * `hello!`
    * Check man page
* _Pipelines_ stdout of one command to stdin of another
* `tee`: Read from stdin and output to stdout and files. 
    * tee writes to both stdout and one or more files
    
## Using Wildcards or Globbing and Pathname expansion
* Wildcards special chars to help quickly specify groups of file names.
* **Wildcards always expand in sorted order**
* Wildcards:
    * `*` Match any chars
    * `?` Match any single char
    * `[chars]` Match any char that's a member of set chars
    * `[!chars]` Match any char _not_ a member of set chars
    * `[[:class:]]` Match any char that's a member of specified class
* Common char classes:
    * `[:alnum:]` Any alphanumeric char
    * `[:alpha:]` Any alphabet
    * `[:digit:]` Any number
    * `[:lower:]` Any lowercase letter
    * `[:upper:]` Any uppercase letter    
* `[A-Z]` or `[a-z]` also work, but some issue with them. What is that?
* The shell expands the wildcards before passing the command to the OS.
    * Part of several processes that bash performs on the text before it carries out our cmd. Different kinds of expansions, but don't know of other processes.
    * `echo *` in this cmd the echo cmd doesn't see the star. bash expands the star which matches all filenames and this list of file names is passed to the echo cmd.
* Pathname expansion is the process by which wildcards and globbing works.
* For hidden files pathname expansion respects default behavior. To show hidden files this almost works `echo .*` but also includes two extraneous results `.` and `..` which refer to pwd and parent dir respectively. 
    * This works `ls -d .[!.]?*` Expands to filenames with one dot no second dot, at least one more additional char following the single dot.
    * `-d Directories are listed as plain files (not searched recursively).`
* Tilde Expansion
    * `echo ~` expands to home dir of current user
    * `echo ~foo` expands to user foo's homedir if account foo exists
### Arithmetic Expansion
* Allows shell prompt to be used as a calculator.
* Uses the form `$((_expression_))`
    * `echo $((3 + 3))`
* Spaces not significant
* Expressions can be nested
    * `echo $(($((5**2)) * 3))` same as `echo $(((5 ** 2) * 3))`
### Brace Expansion
* Strange but pretty useful.
* Leading portion _preamble_ and trailing portion _postscript_.
* brace expression - comma separated list of strings; range of integers; range of single chars
* brace expression pattern may not contain whitespace
* brace expression may be nested
* `mkdir {2009..2011}-0{..9} {2009..2011}-{10..12}` makes dirs for each month
### Parameter Expansion
* More useful in shell scripts than directly on cmd line
* Shows the contents of variables 
    * Example: `echo $USER`
    * `printenv | less` shows a list of all variables available.

### Command Substitution
* This is also a kind of expansion that bash performs.
* Allows us to use the output of a command as an expansion
* Examples:
    * `echo $(ls)`
    * `ls -l $(which cp)`
    * `file $(ls -l /usr/bin/* | grep zip)`
* The general form is `command $(_commands_)`; can also be enclosed by back ticks.
* So basically what's happening is similar to pathname expansion. Like in the first example, ls expands to all files and this is an argument list to the echo command. 
* Basically you're giving a bunch of arguments to the command by using command substitution and expansion. It's still just that one command, like in the examples above, it's `echo file1 file2 ...`; `ls -l /bin/cp`; `file /usr/bin/zzzip /usr/bin/fzzip ...` it's not separate instances of the command like `file /usr/bin/zzzip` followed by `file /usr/bin/fzzip` and so on.     

## Quoting
* Shell performs word splitting in a command's list of arguments on spaces, tabs and newlines. 
    * This means unqouted spaces, tabs and newlines are not considered to be part of the text but serve only as separators.
    * Word splitting also removes extra whitespaces in the list of arguments
* Shell provides a mechanism called _quoting_ to selectively suppress unwanted expansions.
### Double Quotes
* Except `$`, `\` and backtick, all other characters are treated as ordinary characters.
* => (implies) word splitting, pathname expansion (wildcards), tilde expansion and brace expansion are suppressed.
* But parameter expansion, arithmetic expansion and command substitution are still carried out.
* Can use double quotes to work with file names containing spaces.
* Newlines being considered delimiters has a subtle effect on command substitution. `echo $(cal)` vs `echo "$(cal)"`
### Single Quotes
* To suppress all expansions
### Escaping Characters
* To quote only a single character. 
* Using backslash within double quotes of the larger argument. Double quotes used to selectively prevent an expansion.
* _Commands_: `sleep`, `clear` (clear screen), `history` (display contents of history list stored in .bash_history), `script [file]` (to record an entire shell session and save it to a file). 
* How do I make .bash_history record all commands? [Check this out later](https://www.google.com/search?q=recording+all+commands+in+bash+history&oq=recording+all+commands+in+bash+history&aqs=chrome..69i57.12565j1j7&sourceid=chrome&ie=UTF-8)

## The Environment
* Shell or BASH maintains a body of information during our shell session and this information is called the _environment_.
* Data stored in the environment is used by programs to determine facts about our configuration.
* Most programs use config files to store program settings, but some programs also look for values stored in the environment and knowing this we can use the environment to customize our shell experience.
* **What is stored in the Environment?** Shell stores two basic types of data in the environment, but with bash these two are largely indistinguishable.
    * _Shell variables_ are bits of data placed in the environment by bash.
    * _Environment variables_ are basically everything else. 
    * _Aliases_ and _Shell functions_ are programmatic data stored in the environment by the shell in addition to the variables.
* To see what's stored in the environment can use either `set` which is a shell builtin or `printenv` which is an executable. 
    * `set` shows both shell and environment variables, also any defined shell functions (when used with no options). `set | less` output is sorted in a alphabetical order.
    * `printenv` shows only environment variables. `printenv | less` o/p not sorted.
* Some interesting variables, may or may not be present depending on distro:
    * `DISPLAY`: name of display if running GUI. usually is `:0`, meaning first display generated by X server.
    * `EDITOR`: name of (default?) text editor
    * `SHELL`: name of shell program
    * `HOME`: path of your home dir
    * `LANG`: defines char set and collation order of your language
    * `OLD_PWD`: previous working dir
    * `PAGER`: program for paging output. often set to `/usr/bin/less`.
    * `PATH`: colon separated list of directories that are searched when you enter the name of your executable program.
    * `PS1`: refer up.
    * `PWD`: current working dir
    * `TERM`: name of your terminal type. Unix like systems support many terminal protocols; this variable sets the protocol to be used with your terminal emulator.
    * `TZ`: specifies your time zone. most unix like systems maintain the computer's internal clock in _Coordinated Universal Time_ or UTC and then display the local time by applying an offset specified by this variable.
    * `USER`: Your username.
* **Establishing the Environment**: When we log on to system, bash program starts and reads a series of configuration scripts called _startup files_, which define the default environment shared by all users. 
    * This is followed by more startup files in our home dir that define our personal environment.
    * Exact sequence depends on type of shell session started whether it's a login shell or a non-login shell. And also I think it depends on the distro. Not all distros look at the same startup files in the same order.
* Two kinds of shell sessions: login and non-login.
    * _login shell session_: where we are prompted for our username and password. say when we start virtual console session, what is this?
    * _non-login shell session_: say terminal session from GUI
* Startup files for Login Shell Sessions:
    * `/etc/profile`: Global config script applying to all users.
    * `~/.bash_profile`: personal startup file of user. can be used to extend or override settings in global config script.
    * `~/.bash_login: if bash_profile not found, bash attempts to read this file.
    * `~/.profile`: if neither bash_profile nor bash_login found bash attempts to read this. this is default in debian basd distro like Ubuntu.
* Startup files for non-login shell sessions:
    * `/etc/bash.bashrc`: global config script applies to all users.
    * `~/.bashrc`: personal startup file of user. can be used to extend or override settings in global config script.
    * **In addition to reading startup files above, non-login shells inherit the environment from their parent process, usually a login shell.** What does this really mean? And what are it's implications?
* So not sure about how MacOS reads ~/bash_profile and ~/bashrc. 
* But bash_profiles are written in such a way as to read the bashrc file as well.
* And bash_profile for defining the PATH variable and bashrc for everything else. This I think depends on the distro and can change. Can define everything in the bash_profile. Or, define all your shell scripts and aliases and etc. in other custom scripts and `source` them in your bash_profile or bashrc.
* `PATH=$PATH:$HOME/bin`, PATH variable often (depending on distro) set by `/etc/profile` startup file. and can be overriden in the bash_profile. This assignment uses parameter expansion. How does the colon fit in with parameter expansion?
* Examples of bash_profiles, bashrc overrides:
    * `umask 0002` solves problem with shared dirs. What's this problem?
    * `export HISTCONTROL=ignoredups` ignore recording dups of same command in bash_history
    * `export HISTSIZE=10000` increase the size of cmd history
    * `alias l.='ls -d .* --color=auto'` all dir entries beginning with dot
    * `alias ll='ls -l -color=auto'`
* bash_profile; bashrc read only at the beginning of a session. can force bash to reread modified bash_profile or bashrc with `source`. `source .bashrc`
* _Commands:_ `printenv`, `set`, `export` (export environment to subsequently executed programs); `alias`; `source`.
* Ok, so for most Linux and Unix distros, login shell -- then read bash_profile. if not read bashrc. But MacOS is an exception Terminal.App the terminal emulator for MacOS runs a login shell for every terminal window and therefore reads bash_profile for every terminal window. So it really depends on how the terminal emulator you're using opens terminal windows and reads the bash_profile and bashrc files.
    * http://www.joshstaiger.org/archives/2005/07/bash_profile_vs.html
    * https://scriptingosx.com/2017/04/about-bash_profile-and-bashrc-on-macos/
    * https://apple.stackexchange.com/questions/51036/what-is-the-difference-between-bash-profile-and-bashrc
    * https://apple.stackexchange.com/questions/119711/why-doesnt-mac-os-x-source-bashrc
* iTerm related:
    * https://superuser.com/questions/320065/bashrc-not-sourced-in-iterm-mac-os-x
    * https://stackoverflow.com/questions/25025799/profile-bashrc-and-bash-profile-not-running-on-new-terminal-start-up
* Ideas on modifying the bash_profile:
    * https://natelandau.com/my-mac-osx-bash_profile/
  
## Regular Expressions
* _regular expressions_ are symbolic notations used to identify patterns in text.
* Similar to shell's wildcard method of matching file and pathnames but on a much grander scale. Globbing doesn't support any of POSIX grep's meta characters except `*` and `?` and char ranges. and `{}` represents brace expansion. so it's really useful to not get mixed up between globbing and grep, and the meta characters and their meanings in the two contexts.
* regexs vary slightly from tool to tool and language to language.
* Only POSIX std covered here.
* `grep` search through text.
    * `grep` derived from _global regular expression print_.
    * `grep` searches text files for occurance of a specified regex and prints any line containing a match to the standard output.
    * `grep [options] regex [file ...]`
* Commonly used options of `grep`:
    * `-i` or `--ignore-case`
    * `-v` or `--invert match`: print every line that does **not** contain a match.
    * `-c` or `--count`: Print only number of matches and not the matched lines themselves.
    * `-l` or `--files-with-matches`: print name of file that contains a match instead of lines themselves. Useful when grepping through a directory and want to narrow down to a subset of files with that pattern.
    * `-L` or `files-without-match`: inverse of above
    * `-n` or `--line-number`: prefix each matching line with the number of the line within the file.
    * `-h` or `--no-filename`: for multifile searches, suppress output of filenames.
* _Metacharacters and Literals_: 
    * The characters in regex like `abcde` are all _literals_, in that they match themselves.
    * _metacharacters_ are used to specify more complex matches.
    * metacharacters are:
        * `^ $ . [ ] { } - ? * + ( ) | \`
    * backslash char used in few cases to create _metasequences_(?)
        * also used to escape metachars so they can be treated as literals
* Regex metachars are also chars that have special meaning to the shell. Therefore very important to single quote 
our regexs. Because the regex should be passed as is to `grep` and we don't want bash to do anything with the regex that we're trying to provide to `grep`.
* **The Any Character**: dot or period character, used to match any character. If included in a regex will match any char in that chat position.
    ```
    grep -h '.zip' dirlist*.txt
    bunzip2
    bzip2
    bzip2recover
    gunzip
    gzip
    gpg-zip
    unzipfx
    ...
    ```
    * The `zip` program was not found, because inclusion of the dot metachar in our regex increased length of our required match to 4 chars.
    * If nay files had contained file extension `.zip`, they would've been matched, because the period char in file extension is treated as "any char" too.
* **Anchors**: `^` caret and `$` dollar signs are treated as anchors in regexs.
    * `^` causes match to occur only if regex is found at beginning of the line.
    * `$` causes match to occur only if regex is found at the end of the line.
    ```
    grep -h '^zip' dirlist*.txt
    zip
    zipcloak
    ...
    ```
    ```
    grep -h 'zip$' dirlist*.txt
    gunzip
    funzip
    ...
    ```
* `/usr/share/dict` dir may contain one or several dictionaries.
    * `grep -i '^..j.r$' /usr/share/dict/words`
* **Bracket Expressions and Character Classes**: Match a single char from a specified set of chars using bracket expressions. Using bracket expressions can specify a set of chars (including otherwise metachars) to be matched.
    ```
    grep -h '[bg]zip' dirlist*.txt
    bzip
    gzip
    ```
    * A set may contain any number of chars
    * Metachars lose special meaning in the brackets
    * `^` still has meaning in brackets, means negative; loses this special meaning if not the first char in the bracket expression. `[^bg]` gives the negative of b and g while `[b^g]` matches b or ^ or g.
    * `-` used to indicate char range
    ```
    grep -h '[^bg]zip' dirlist*.txt
    bunzip2
    gunzip
    unzip
    prezip-bin
    ...
    ```
* Character ranges:
    ```
    grep -h '^[A-Z]' dirlist*.txt
    MAKEDEV
    GET
    ...
    grep -h '^[A-Za-z0-9]' dirlist*.txt
    ```
* `grep -h [A-Z] dirlist*.txt` will match every filename containing an uppercase letter. while `grep -h '[-AZ]' dirlist*.txt` will match every filename containing a dash, uppercase A or uppercase Z.
* POSIX Character ranges -- google for it. Basically you want to use this if `echo $LANG` is `en_US.UTF-8`. Because the POSIX collation order follows the dictionary order: `aAbBcC...` while the ASCII collation order is `ABCDE...abcde...` and so the range [A-Z] will work as expected when using ASCII collation order but not as expected when using the POSIX collation order.
* To see locale settings `locale` cmd
* POSIX Basic vs Extended Regular Expressions: BRE vs ERE. Difference between the two is a matter of metacharacters recognized.
    * BRE recognizes only `^ $ . [ ] * -` as metacharacters. All other chars are considered literals.
    * ERE adds these metachars `( ) { } ? + |`
    * BRE treats `( ) { }` as metachars if they are escaped with a backslash.
    * In ERE if there's a backslash preceding any metachar then it's treated as a literal.
* **Alternation**: Allows a match to occur from among a set of expressions.
    ```
    echo "AAA" | grep -E 'AAA|BBB|CCC'
    AAA
    ```
    * Use parens `()` to combine alternation with other regex elements.
    ```
    grep -Eh '^(bz|gz|zip)' dirlist*.txt  -- begins with either bz, gz or zip
    
    grep -Eh '^bz|gz|zip' dirlist*.txt -- begins with bz or contains gz or contains zip
    ```
* **Quantifiers**: Specifying the number of times an element is matched
    * `?` -- Match an element zero times or one time. In effect "make the preceding element optional."
    * Phone number match example: trying to match cases where the first 3 digits are in parens and not in parens both.
    ```
    echo '(555) 123-4567' | grep -E '^\(?[0-9][0-9][0-9]\)? [0-9][0-9][0-9]'
    (555) 123-4567
    echo '555 123-4567' | grep -E '^\(?[0-9][0-9][0-9]\)? [0-9][0-9][0-9] [0-9][0-9][0-9][0-9]'
    555 123-4567
    ```
    * We follow the paren chars with the question mark to indicate they are to matched zero or one time.
    * Since parens are metachars in ERE precede them with backslash.
* `*` -- Match an element zero or more times.
* `+` -- Match an element one or more times. Works much like `*` but requires at least one instance of preceding element to cause a match.
* `{ }` -- Match an element a specific number of times. {} used to express min and max numbers of required matches. May be specified 4 possible ways.
    * `{n}` -- Match the preceding element if it occurs exactly n times.
    * `{n,m}` -- Match the preceding element if it occurs n times, but no more than m times. Between n and m.
    * `{n,}` -- Match the preceding element if it occurs n or more times.
    * `{,m}` -- Match the preceding element if it occurs no more than m times.
    ```
    echo '(555) 123-4567' | grep -E '^\(?[0-9]{3}\)? [0-9]{3}-[0-9]{4}'
    (555) 123-4567
    ```
## File Search
* `locate`- find files by name
* `find` - search for files in a directory hierarchy
* `xargs` - Often used with file-search commands to process the resulting list of files. 
    * Build and execute command lines from standard input.
* `touch` - change file times.
* `stat` - display file or filesystem status.
* `locate`:
    * Performs a rapid db search of pathnames and outputs every name that matches given substring.
    * Example `lcoate bin/zip`, `locate` will seach it's db of pathnames and output any that contain the string bin/zip
    * Can be combined with grep for more complex search. `locate zip | grep bin`
    * _locate_ database is created by another program called _updateddb_, usually run periodically as a cron job. Most systems run _updateddb_ daily. So won't have the latest list of files.
    * Can run the _updateddb_ as superuser
* `find`: `locate` can find files based solely on name. `find` searches given directory and subdirectories for files based on a variety of attributes.
    ```
    find ~ -- produces a list of files in the home dir. simple use
    -- or, pipe to wc -l to count number of files in home dir
    find ~ | wc -l
    ```
* `find` program can be used to identify files that meet specific criteria and it does this through application of `tests`, `actions` and `options`. This is different compared to how regular commands have just options and arguments. You have _tests_, _actions_ and _options_ for `find`.
* **Tests** -- So you have a bunch of tests that you can use for identifying files
* **Operators** -- And you can combine these tests with operators like `-and`, `-or`, `-not`, and the `()` parens for grouping these expressions to identify files with ever more specificity.
* **Actions** -- `find` allows actions to be performed on the files returned by the search and this is by specifying actions in your `find` command.
    * Predefined actions that the `find` cmd provides
    * User-defined actions by using the `-exec` action: `-exec your_command {};`
* **Options** -- Used to control scope of a find search. Used with other tests and actions in find expression. Defines depth of search and different mount points etc.
* So the general format of the `find` cmd is:
    * `find directory directory2 ... tests(tests combined with operators) options actions(predefined or user defined)` -- can specify single or multiple directories 
    ```
    find ~ -type -f -name "*.jpg" -size +1M | wc -l -- Count number of jpg files of size >1M 
    
    find ~ \(-type f -not -perm 0600\) -or \(-type d -not -perm 0700\) --default action of `find` is to print all matching files to standard input.
    --or single quoting when using the parens
    find ~ '(-type f -not -perm 0600) -or (-type d -not -perm 0700)'
    ``` 
* `-exec your_command '{}' ';'` {} is a symbolic representation of current pathname. semicolon is a required delimiter indicating end of cmd.
* Executing user-defined action interactively, by using the `-ok` action instead of the `-exec` action. user prompted before execution of each specified command.
    * `find ~ -type f -name 'bar*' -ok ls -l '{}' ';'`
* When the `-exec` action is used, it launches a new instance of the specified cmd each time a matching file is found. Sometimes we may prefer combining all search results and launching a single instance of command. `ls -l file1 file2 ...` instead of:
    ```
    ls -l file1
    ls -l file2
    ...
    ```
* Two ways to do this. Using traditional `xargs` external cmd or using new feature of `find`.
    * By changing trailing semicolon char to plus sign, activate ability of `find` to combine search results into an argument list for single execution of desired command.
    ```
    find ~ -type f -name 'bar*' -exec ls -l '{}' ';' -- executes ls each time a matching file is found.
    find ~ -type f -name 'bar*' -exec ls -l '{}' + -- ls has to execute only once
    ```
    * Same result as above using `xargs`, `xargs` accepts input from standard input and converts it into an argument list for a specified command.
    ```
    find ~ -type f -name 'bar*' -print | xargs ls -l
    ```
    * When a cmd line exceeds the max length supported by the system, xargs executes specified cmd with the max number of arguments possible and then repeats this process until the standard input is exhausted. run `xargs --show-limits` to see max size of cmd line.
* Dealing with files that have embedded spaces. By default spaces are treated as delimiters by bash and xargs and you can't really can't handle them file within filenames. but `find` and `xarg` allow the optional use of a null character as argument separator. 
    * ASCII null char represents number zero, while space char is represented by number 32. 
    * `find` provides action `print0`, which produces null separated output instead of space separated output. 
    * `xarg` has the `--null` option which accepts null separated input. When you use `-null` option with `xargs`, xargs ignores the spaces and is really looking for the nulls to delimit the arguments.
    * `find ~ -iname '*.jpg' -print0 | xargs --null ls -l` this handles filenames with embedded spaces gracefully.
* An interesting example:
    ```
    mkdir -p playground/dir-{00{1..9},0{10.99},100} -- makes a 100 dirs
    touch playground/dir-{00{1..9},0{10.99},100}/file-{A..Z} -- makes 26 files in each of the 100 dirs
    ```
* `stat`: sort of like `ls`; cmd reveals all that the system understands about a file and its attributes.  
* http://www.oracle.com/technetwork/articles/calish-find-087766.html

## Networking
* `ping`: Most basic n/w cmd. sends a special n/w packet called IMCP ECHO_REQUEST to specified host. Most hosts reply to it allowing the connection to be verified. For security some may not reply. Also common for firewalls to block IMCP traffic.
* `traceroute`: displays list of all "hops" n/w traffic takes to get from local host to remote. `***` for routers that don't provide info.
* `netstat`: examine network settings and statistics. can do lot of stuff with this.
    * `netstat -ie` shows n/w interfaces on system. _eth0_ is ethernet interface _lo_ is loopback interface, virtual interface the system uses to "talk to itself."
    * Look for UP, presence of valid IP address in `inet addr` field.
    * If using DHCP (Dynamic host config protocol), valid ip in `inet addr` confirms DHCP is working.
    * `netstat -r` shows kernel n/w routing table.
* `ftp`: transfer files over n/w. does so in clear. so not useful anymore.
* `lftp`: better than ftp
* `wget`: Non-interactive n/w downloader. Pretty cool. Downloads webpages and all. Can download entire websites. Check man page.
* Secure communication with remote hosts -- SSH or secure shell
    * Solves 2 basic problems of secure communication
        * First, authenticates that the remote host is who it says it is (preventing man-in-the-middle attacks)
        * Second, encrypts all communication between local and remote hosts.
* SSH consists of 2 parts:
    * SSH server: runs on remote host listens for incoming connections on port 22.
    * SSH client: on local system to communicate with the remote server/host.
* Most common implementation of ssh is _OpenSSH_ from BSD project. To enable system to receive remote connections must have _OpenSSH-server_ package installed, configured, and running. And if behind firewall, must allow incoming n/w connections on TCP port 22.
* Can install OpenSSH-server and use localhost as the name of remote host. this way local system will create connections with itself.
* First time ssh to a server, we get a msg saying this remote server is not known and do you want to trust it? And you type yes.
    * `ssh some-server` also `ssh guy@some-server`
* If ssh auth is not successful, man in the middle warning shown.
    * Usually due to OS or ssh server reinstall on remote host. Remove previous entry from ~.known/hosts and retry.
    * Or actual man in middle attack. So check with remote host admin when you see this msg.
* Can also execute single commands with ssh:
    ```
    ssh server 'ls *' > dirlist.txt -- do an ls on remote server and direct o/p to a file on our local system
    -- single quote because we want the command to go to the remote server. and no pathname expansion to be performed on local system.
    ```
* `scp` and `sftp`: Two programs provided by OpenSSH, makes use of SSH-encrypted tunnel to copy files over the n/w. 
* What's the difference b/w scp and sftp? Is sftp faster than scp?
* `sftp` does not require ftp server to be running on remote host (advantage over conventional ftp). Only requires the SSH server. So any remote machine that can connect with the SSH client can also be used as a FTP-like server.  

## Shell Scripting Basics
* _shell script_ is a file containing a series of commands.
* shell reads this file and carries out the commands as though they were entered on the command line.
* shell is unique in that it is 1. a powerful command-line interface to the system and 2. a scripting language interpreter.
* most things that can be done on cmd line can be done in scripts and vice-versa.
* High level steps of writing a shell script:
    * Write script
    * Make the script file executable
    * Add the location of the script to the PATH variable so bash automatically find the script when you type it's name and avoid typing full path to the script.
* Simple script:
    ```
    #!/bin/bash
    # Simple script
    echo 'Hello World!'
    ```
    * `#!` is the _shebang_ construct. used to tell the system name of the interpreter to be used to execute the following script. should be included in all shell scripts.
    * Enable permissions with 755 - executable for all and 700 executable for owner. scripts must be readable to be executed.
    * Can create your own bin dir in home dir and add all your custom scripts there. or add to `usr/local/bin`.
    * In bashrc or bash_profile: `export PATH=~/bin:"$PATH"`
* `. .bashrc` `.` dot cmd is a synonym for the `source` cmd. it's a shell builtin.
* May consider using long option names in scripts to improve readability.
* Can break up long, complex cmds in scripts with indentation and line continuation. line continuations are backslash-linefeed sequences. basically the `\ ` at end of line of multiline bash cmds. so also you can think of this as escaping the newline char which is parsed as a word delimiter by bash when it does word splitting on options and arguments and expansions. 
* scripts can use tabs for indentation but cmd line cannot because tabs used to activate completion.  