## Intro

Useful cmds and constructs for creating shell scripts. Let's practice writing the scripts in the actual github section and use the wiki section for notes, explanations and quick reference.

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

## Useful Stuff
* A quoted string may include newlines, and therefore contain multiple lines of text. Shell will keep reading the text until it encounters the closing quotation mark. Works also on the command line.
```
# In script:
echo " Stuff
  stuff
stuff "

# On cmd line:
echo " Stuff
> stuff
> stuff 
"
```
* The leading `>` char us the shell prompt contained in `PS2` shell variable.

* **Variables and Constants**: Just use it or create it. Shell doesn't require variable to be first declared.
    * Because of this got to pay attention to the spelling of your variables.
    ```
    foo="yo"
    echo $foo
    yo
    echo $fool
        
    ```
    * In the above, `echo $fool` creates a variable called fool and set it to an empty value.
* Rules for variable naming:
    * Variable names may consist of alphanumeric and underscore characters.
    * First char of a variable name must be either a letter or an underscore.
    * Space and punctuation symbols are not allowed.
* Shell makes no distinction between variables and constants, these terms mostly for our convenience.
* Common convention is to use uppercase names for constants and lowercase for variables.
* `HOSTNAME`: shell variable that stores the network name of the machine.
* Shell provides a rarely used feature to enforce immutability of constants.
    * `declare -r TITLE="Home page"`
    * `declare -i distance=5` -- to declare as an integer. but again rarely used. may be used for some formal scripts.
* So variable assignment and expansion:
    ```
    var=10 ## for assignment
    ## Expansions:
    $var      # use the variable
    ${var}    # same as above
    ${var}bar # expand var, and append "bar" too
    $varbar   # same as ${varbar}, i.e expand a variable called varbar, if it exists.
    ```
    * https://stackoverflow.com/questions/8748831/when-do-we-need-curly-braces-around-shell-variables
* Assigning the results of a command to a variable:
    * `d=$(ls -l file)`
    * Can also enclose the `ls -l file` in back ticks.
* **Here Documents**
    * A different way of I/O redirection, where we embed a body of text into our script and feed it into the standard input of a command. 
    ```
    command << token
    text
    token
    ## Example of above form, using cat and a here document:

    cat << _EOF_
    Humpty dumpty
    sat on a wall
    ...
    _EOF_
    
    ## Instead of with echo:
    echo " Humpty dumpty
    sat on a wall
    ..."    
    ``` 
    * String _EOF_ (end of file, common convention) marks end of embedded text. This token must appaer alone with no trailing spaces on the line to mark the end of the here document.
    * Single and double quotes are ignored by bash in here documents. Meaning, single and double quotes don't work and prevent expansions in here documents. So can freely embed quotes in here documents.
    ```
    foobar="some text"
    cat << _EOF_
    > $foobar
    > "$foobar"
    > '$foobar'
    > \$foobar
    > _EOF_
    some text
    "some text"
    'some text'
    $foobar
    ```
    * Here documents can be used with any command that accepts standard input. 
    ```
    ## Pass a series of cmds to ftp program to retrieve a file from remote host:
    ftp -n << _EOF_
    open $FTP_SERVER
    cd $FTP_PATH
    ...
    _EOF_
    ```
    * Changing redirection operator from `<<` to `<<-`, means shell will ignore leading tab chars in the here document. Means here doc can be indented => better readability.

## Shell functions
* "Miniscripts" located within larger scripts.
* Two ways of defining functions
    ```
    function name {
             commands
             return 
    }
    ```
    ```
    name () {
            commands
            return
    }
    ```
* Both forms are equivalent.
* For function calls to be recognized as shell functions and not interpreted as names of external programs, shell function definitions must appear in the script before they are called.
* Variables and constants in shell are by default global variables.
* In order to create local variables local to the shell function, need to declare those variables with the `local` keyword before assignment.
    ```
    local foo
    foo=1
    ```
* Top-down design - allows us to break large, complex tasks into many small, simple tasks.
* By adding empty functions, called _stubs_ in the program, we can verify the logical flow of the program at an early stage. Within a stub good idea to include something that provides some feedback to us, with an `echo` or a `print` statement.
* `<pre>...</pre>` html tags for preserving the formatting of the content within.
* Shell functions in your `.bash_profile` or `.bashrc`, preferred method of creating small commands for personal use instead of aliases. Since aliases are very limited in the kind of commands and shell features they support, whereas shell functions allow anything that can be scripted.

## Flow Control: Branching or testing and deciding with IF statement
* General form of the `if` statement:
    ```
    if commands; then
        commands
    [elif commands; then
        commands...]
    [else 
        commands]
    fi
    ```
* Example
    ```
    # Single line if statement
    if [$x = 5]; then echo "equals 5"; else echo "does not equal 5"; fi
    ``` 
* Exit Status: Commands, scripts and shell functions all, everything that executes through bash issues a value to the system when terminated. Value is an integer in range 0-255.
    * 0 indicates success, any other value indicates failure.
    * shell provides parameter to examine exit status. `echo $?` where `?` stores the exit status of the last command run
    * man pages often include section for "Exit Status", describing different failures.
* `true` command always executes successfully and returns a status of `0`. `false` always returns exit status of `1`. both are shell builtins.
    * Can use these to verify the working of `if` statement.
* Using test. `test` command performs a variety of checks and comparisons. two equivalent forms:
    * `test expression`
    * [ expression ] `more popular`
* File expressions, expressions used to evaluate status of files. http://tldp.org/LDP/Bash-Beginners-Guide/html/sect_07_01.html
    ```
    FILE=~/.bashrc
    if [-e "$FILE"]; then
        if [-f "$FILE"]; then
            echo "$FILE is a regular file."
        fi
        if [-d "$FILE"]; then 
            echo "$FILE is a directory."
        fi
    else 
        echo "$FILE does not exist"
        exit 1
    fi
    exit
    ```
    * Parameter $FILE is quoted within the expressions as defense against parameter being empty. Not required for it be quoted. 
    * If $FILE were to be empty would cause an error, the operators would be interpreted as non-null strings rather than operators. Using the quotes around the parameter ensures that the operator is always followed by a string, even if the string is empty.
    * `exit` cmd accepts a single optional argument, which becomes the script's exit status. defaults to `0` if no argument passed.
    * `exit` cmd in example above on last line is a formality not doing anything since when a script _runs off the end_ or reaches end-of-file, it terminates with exit status of `0` by default.

* Shell functions can also return an exit status by passing integer argument to `return`. Using above example within larger script, last line `echo "$FILE does not exist"` `return 1`.
* When using `<` or `>` operators in if test then should be quoted otherwise interpreted as redirection.
* More modern version of `test` has syntax: `[[ expression ]]`. Where `expression` is an expression that evaluates to either a `true` or `false`.
* `[[ ]]` commands similar to `test` supports all of its expressions, but add an important new string expression.
    * `string =~ regex` returns true if string1 is matched by ERE regex.
    * With `[[ ]]`, `==` operator supports pattern matching same way as pathname expansion does. So makes `[[ ]]` useful for evaluating file and pathnames.
* `(( ))` compound command for operating on integers. supports full set of arithmetic evaluations. Since `(( ))` is part of shell syntax and deals only with integers recognizes variables by name and doesn't require expansions to be performed.
* Combining expressions: AND, OR, NOT. with `test`: `-a`, `-o` and `!`. With `[[]]` and `(())`: `&&`, `||` and `!`.
    * Can use parens to group expressions. Should be escaped `\(...\)`.
* Control Operators: Alternate way of branching:
    * `command1 && command2`: command1 is executed and command2 is executed if, and only if, `command1` is successful.
    * `command1 || command2`: command1 is executed and command2 is executed if, and only, `command1` is unsuccessful.
* `id` command, `-u` outputs numeric id of effective user. superuser is always zero. 
    
## Reading keyboard input with the read command
* `read [-options] [variable...]` it's a shell builtin
* Can be used to read keyboard input or, when redirection is employed, a line of data from a file.
* If no variable is supplied, the shell variable REPLY contains the line of data.
* Options:
    * `-a`: Assign input to array starting with index 0
    * `-d` _delimiter_: first char in string _delimiter_ is used to indicate end of input, rather than a newline char.
    * `-e`: Use Readline to handle input. Allows input editing in same manner as the command line.
    * `-n` _num_: Read _num_ chars of input, rather than an entire line.
    * `-p` _prompt_: display _prompt_ for input
    * `-r`: Raw mode. Do not interpret backslash chars as escapes.
    * `-s`: Silent mode. Don't echo chars to display as they are typed. Useful for inputting passwords and other confidential info.
    * `-t` _seconds_: Timeout. Terminate input after _seconds_. returns non zero exit status if times out.
    * `-u` _fd_: Use input from file descriptor _fd_, rather than std input.
* Basically _read_ assigns fields from standard input to the specified variables.
* `echo -n` suppress trailing newline
* Separating input fields with shell variable IFS or Internal Field Separator.  
    * Default value of _IFS_ contains a space, a tab, and a newline char, each of which will separate items from one another.
    ```
    IFS=":" read user pw uid gid name home shell <<< "$file_info"
    ```
    * In above example, `IFS=":"`, an example of the shell allowing one or more variable assignments taking place immediately before a command. These assignments alter the environment for the command that follows. Effect is temporary, only changing the environment for the duration of the command. Alternate way of doing this is:
    ```
    OLD_IFS="$IFS"
    IFS=":"
    read user pw uid gid name home shell <<< "$file_info"
    IFS="$OLD_IFS"
    ```
    * `<<<` operator indicates a `here string`. Like a here document, but shorter, consisting of a single line.
    * piping the line from the file to read won't work because of how cmds in a pipeline are executed in subshells. `echo "$file_info" | IFS=":" read user pw uid gid name home shell` won't work.
* In bash and other shells, pipelines create _subshells_, which are copies of the shell and its environments that are used to execute the command in the pipeline.
* _subshells_ create copies of the environment for the processes to use while they execute. When the processes finish, the copy of the environment is destroyed. This means that _a subshell can never alter the environment of its parent process_.
    * `echo "foo" | read`: _read_ assigns value foo to REPLY in its subshell environment, but when the command exits, the subshell and its environment are destroyed, and the effect of the assignment is lost.
    * Using here strings is one way of working around this behavior.
* Can validate input with the _read_ and _if_ statements.
* Can create selection menus and use the read statements to get the choice from user.

## Looping with WHILE 
* `while commands; do commands; done` general syntax.
* Evaluates exit status of list of commands. As long as exit status is 0, performs commands inside of the loop.
* Breaking out of a loop: 
    * `break`: immediately terminates the loop.
    * `continue`: causes the remainder of the loop to be skipped, and program control resumes with the next iteration of the loop.
    * Usually used when creating an endless loop with `while true; do ...; done`.

## Looping with UNTIL
* Much like _while_, but instead exits a loop on zero exit status.
* `while` vs `until` depends on what allows the clearest test to be written.

## Reading files with loops
```
#!/bin/bash

# read lines from file

while read distro version release; do 
    printf "" \
    ...
    ...
done < distros.txt 
```
* To redirect file to loop, place redirection operator after `done` statement. 
    * Loop will use `read` cmd to input fields from redirected file. 
    * read cmd will exit after each line is read, with 0 exit status till end-of-file is reached. At which point read will exit with non zero status and terminate loop.
* Also possible to pipe standard output to a loop. Important to remember that a pipe will execute the loop in a subshell and any variables created or assigned within loop will be lost when loop terminates.

## Troubleshooting 
* Use `set` for tracing. `set -x` _Print commands and their arguments as they are executed._ `set +x` to turn off tracing.

## Branching with CASE
* General syntax is:
    ```
    case word in
      [pattern [| pattern]...) commands ;;] ...
    esac
    ```
* Example:
    ```
    case $REPLY in 
        0) echo "Program done."
           exit
           ;;
        1) echo "foobar"
           exit
           ;;
         2) echo "foo"
            exit
            ;;
         *) echo "Invalid entry" >&2
            exit 1
            ;;
    esac
    ```
* _case_ cmd looks at value of _word_, in above example value of REPLY variable and attempts to match it against one of the specified _patterns_.
* When a match is found, the _commands_ associated with the specified patterns are executed. 
* After a match is found, no further matches are attempted.
* Patterns used by case are same as ones used by pathname expansion.
* Patterns are terminated with a `)` character.
* `*)` matches any value of word. good practice to include this as last pattern to catch any possible invalid values.
* Can use `or` to match on patterns useful for matching both lower and uppercase chars. Example: `q|Q` or `a|A`. 

## Positional Parameters
* Shell provides a set of variables called positional parameters that contain the individual words on the cmd line.
* The variables are named 0 through 9 and beyond. To access more than 9 parameters, can use parameter expansion, enclose the number in braces, ${10}, %{55} etc.
* Even when no arguments are provided, $0 will always contain the first item appearing on the cmd line, which is the pathname of the program being executed.
* `$#` is a variable provided by the shell for storing the number of arguments on the cmd line.
* `shift` builtin that provides access to many arguments. Example `cmd *` where * expands to the files in the directory. 
    * `shift` cmd causes each parameter to "move down one" each time it is executed.
    * With `shift` possible to get by with only one parameter in addition to $0 which never changes.
    ```
    count=1
    while [[$# -gt 0]]; do
        echo "Argument $count = $1"
        count=$((count + 1))
        shift
    done
    ```
    * Each time shift is executed, value of $2 is moved to $1, value of $3 is moved $2 and so on. And value of $# is reduced by 1.
* `basename $0` basename cmd removes leading portion of a pathname, leaving only basename of a file.
* Handling all positional parameters at once or en masse with `$*` or `$@` variables.
    * `$*` Expands into list of positional parameters , starting with 1. When surrounded by double quotes, expands into a double quoted string containing all the positional parameters, each separated by the first char of the IFS shell variable (by default a space char).
    * `$#` Expands into a list of positional parameters, starting with 1.When surrounded by double quotes, it expands each positional parameter into a separate word surrounded by double quotes.
    * "$@" is useful for most situations, and gets us the word as entered on the cmd line.

## Looping with FOR
```
for variable [in words]; do
    commands
done
```
    * _variable_ is the name of a variable that will increment during the execution of the loop
    * _words_ is ann optional list of items that will be sequentially assigned to _variable_
    * _commands_ are commands to be executed on each iteration of the loop.
```
for i in A B C D; do echo $i; done
A
B
C
D
```
    * Each time loop is executed, a word is assigned to variable `i`.
* Can generate the _word_ list in a number of ways with brace expansion, pathname expansion or command substitution.
* If the optional _in words_ portion of the _for_ cmd is omitted, _for_defaults to processing the positional parameters.
* c language form of `for`. recent versions of bash support this as well.
    ```
    for ((expression1; expression2; expression3)); do
         commands
    done
    ```
    * _expression1_ used to initialize conditions for loop.
    * _expression2_ used to determine when loop is finished.
    * _expression3_ carried out at end of each loop.
    ```
    for ((i=0; i<5; i=i+1)); do
        echo $i
    done
    ```
## String and Numbers
* Parameter expansions: You have have your regular expansions, covered above. And there are a few other esoteric expansions.
* Expansions to manage empty variables:
    * `${parameter:-word}` If parameter is unset or empty, this expansion results in value of word. But value of word is not assigned to parameter.
    * `${parameter:=word}` Also assigns value of word to parameter. Positional and special parameters cannot be assigned this way.
    * `${parameter:?word}` If parameter is unset or empty, expansion causes the script to exit with an error and contents of word are sent to the standard error.
    * `${parameter:+word}`If parameter is unset or empty, expansion results in nothing. Else, word is substituted for parameter, but value of parameter is not changed.
* Expansions that return variable names:
    * `${!prefix*}` or `${!prefix@}` both are the same. Returns names of existing variables with names beginning with prefix. e.g: `echo ${!BASH*}`
* String operations and expansions:
    * `${#parameter}`: expands into length of string contained in _parameter_. If _parameter_ is `@ or *` then expansion results in number of positional parameters.
    * `${parameter:offset}` or `${parameter:offset:length}`: Used to extract portion of string contained in _parameter_. Extraction begins at offset and goes till end of string, unless length is specified. If offset is negative, start from end of string. Negative vals must be preceded by space so to not clash with `${parameter:-word}`.
    * `${parameter#pattern}` or `${parameter##pattern}`: Remove a leading portion of string contained in parameter defined by pattern. pattern is wildcard pattern like ones in pathname expansion. # removes shortest match while ## removes longest match.
    * `${parameter%pattern}` or `${parameter%%pattern}`: Same as above remove pattern from end of string.
    * `${parameter/pattern/string}`: replace pattern with string, only the first occurrence.
    * `${parameter//pattern/string}`: replace pattern with string, all occurrences.
    * `${parameter/#pattern/string}`: replace pattern with string, requires match to occur at beginning of string.
    * `${parameter/%pattern/string}`: replace pattern with string, requires match to occur at end of string.
    * `/string` can be omitted causes pattern in parameter to be deleted.
* These expansions are good to know. String manipulation ones can be used as substitutes for say sed or cut. 
* Expansions improve efficiency of scripts by eliminating use of external programs.
* `time`: cmd for measuring execution of a given cmd.
* `bc`: very extensive math program for the cmd line.

## Group Commands and Subshells
* Group cmd: `{ command1; command2; [command3; ...] }`
* Subshell: `( command1; command2; [command3;...] )`
* Both used to manage redirection.
* Group cmd executes all of it cmds in the current shell.
* Subshell executes cmds in a child copy of the current shell. Which means the environment is copied and given to a new instance of the shell. When subshell exits, copy of environment is lost, so any changes made to subshell's environment, including variable assignment, are lost as well. 
* => in most cases, unless script requires subshell, group cmds are preferable to subshell.
* Group cmds both faster and require less memory.
* _Process substitution_ is an esoteric expansion that preserves the variables assigned in the sub cmds of a cmd. 
    * `<(list)` for processes that produce std output.
    * `>(list)` for processes that intake std input.
    * _list_ is a list of commands.
* Can use with read to read from std input: `read < <(echo "foo")`
* Process substitution allows us to treat the output of a subshell as an ordinary file for purposes of redirection. Since it's a form of expansion we can examine its real value: `echo <(echo "foo")` shows the output of the subshell is provided by a file like `/dev/fd/<number>`.
* *Traps*:
* *Asynchronous execution with Wait*:
* *Named pipes*:

