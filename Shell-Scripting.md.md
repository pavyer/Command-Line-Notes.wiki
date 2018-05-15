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
    

