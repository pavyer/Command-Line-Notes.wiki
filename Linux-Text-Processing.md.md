## Intro
Also consult the man page of the actual cmd that you're going to use because there may be significant differences for the task based on whether you use the BSD distro or GNU coreutils distro of the program.
Keep adding to here as you find out more about the commands. 
 

## `cat`  
* `b` BSD or `n` GNU: number non-blank lines
* `s`: squeeze or suppress multiple adjacent empty line to single blank line
* `t`: Display non-printing characters (see the -v option), and display tab characters as `^I'.
* `e`:  Display non-printing characters (see the -v option), and display             a dollar sign (`$') at the end of each line.
* `v`: Display non-printing characters so they are visible. Try this out and see what difference there is in using this and `t` and `e` options.

## `sort` Sort lines of text files
* sorts contents of stdin or one or more files specified on cmd line and sends results to stdout
    ```
    sort > bar.txt
    c
    b
    a
    cat foo.txt
    a
    b
    c
    ```
* sort can be used to merge multiple files into a single sorted whole.
    * `sort file1 file2 file3 > file_consolidated`  
* By default, sorting is performed on the entire line, starting with the first character.
* Interesting options:
    * `-b or --ignore-leading-blanks`: Ignore leading spaces in lines and calculate sorting based on first non-whitespace character in the line.
    * `-f --ignore-case`: Make sorting case insensitive.
    * `-n --numeric-sort`: Perform sorting based on numeric evaluation of string. This option allows sorting to be performed on numeric values rather than alphabetic values.
    * `-r --reverse`
    * `-k --key=field1[,field2]`: Sort based on a key field located from _field1_ to _field2_ rather than the entire line.
    * `-m --merge`: Treat each argument as the name of a presorted file. Merge multiple files into a single sorted result without performing any additional sorting. Basically the same as `cat` on the list of arguments or list of files. Not sure where this would be useful.
    *  `-o --output=file`: Send sorted output to _file_ rather than to stdout. So can use this option instead of redirection o/p to a file.
    * `-t --field-separator=char`: Define the field separator character. By default, fields are separated by spaces or tabs. _So spaces are recognized by sort as field delimiters._
* `ls -l /usr/bin | sort -nr -k 5 | head` so this is basically reverse numerical sort on the file sizes. For illustration of the `-n` and `-k` options. This can be done with ls as `ls -lSr`
* In db terms we can specify one or more key field to use as sort keys.
* `foo bar` sort sees this line as having two fields, because whitespace chars (both spaces and tabs) are used as delimiters between fields and delimiters are included in the field when sorting is performed.
* Can perform sort on multiple keys.
    * `sort --key=1,1 --key=2n file` --If you don't specify the second field in the first option then the sort cmd will sort from field 1 to end of line, if you leave it as `--key=1`. So with this cmd what we're saying is first sort on the first column and once this is sorted go to the second column and do a numeric sort. So the order of the options determines how the overall sort is done. 
* Another cool thing about the key option is that it allows you to specify offsets within a field on which to sort.
    * `sort -k 3.7nbr -k 3.1nbr ... file` -- `-k 3.7` says, start sort at the 7th character of the 3rd field. `nbr` are options for numeric, ignore blank spaces and reverse. Once the first `-k 3.7` sort is done, then within this result set do a sort starting at the first char of the 3rd field. `-k 3.1`
* Can specify chars other than whitespaces (spaces and tabs) to be used a delimiter.
    * `sort -t ':' -k 7 file`
* More explanation on how `-k` works: https://unix.stackexchange.com/questions/52762/trying-to-sort-on-two-fields-second-then-first
* Of some interest: https://stackoverflow.com/questions/930044/how-could-the-unix-sort-command-sort-a-very-large-file

## Uniq
* For uniq to do its job, the input _must_ be sorted first.
    * This is because `uniq` _only_ removes duplicate lines that are adjacent to each other.
* Interesting options:
* Check man page of the `uniq` being used for options and their behavior.

## Other Commands
* `cut`
    * `--complement` --extract entire line of text except those portions specified by `-c` and/or `-f`.
* `paste`: merge lines of files. Check man page.
* `join`: join lines of two files on a common field. Check man page.
* `comm`: Compare two sorted files line by line. Check man page.
* `diff`: https://unix.stackexchange.com/questions/81998/understanding-of-diff-output/216131 and https://stackoverflow.com/questions/2529441/how-to-read-the-output-from-git-diff
* `patch`: Apply a diff to an original.
* `tr`: transliterate or delete characters. sort of like character based search and replace operation.
    * Transliteration is process of changing chars from one alphabet to another.
    * `echo lowercase | tr a-z A-Z` makes it uppercase. transliterates the range a-z to A-Z.
    * `tr` allows chars to be deleted. `tr -d '\r' <dos file> > unix_file` convert windows file to unix file.
    * `tr -help`
    * ROT13 trivial encryption on text:
        * `echo "text"| tr a-zA-Zn-za-mN-ZA-M` --repeating this on the output of this command gets the original text back.
    * `echo "aaabbbccc" | tr -s ab` => `abcc` can squeeze/delete repeated instances of a char. 
    * `echo "abcabcabc" | tr -s ab` => `abcabcabc` but must adjoining.
* `aspell`
* `nl`: Check options in man page
* `fold`: wrap each line to specified length.
    * `-w`: width default is 80
    * `-s`: break at last available space before line width is reached.
* `fmt`: of dubious usefulness
* `printf` _print formatted_: Seems really useful and is pretty deep in terms of what we can do with this.
    * The C statement implemented in many languages including the shell.
    * In shell is a builtin
    * Works like this: `printf "format" arguments`
    * The command is given a string containing a format description, which is then applied to a list of arguments.
    * Trivial example:
    ```
    printf "I formatted the string: %s\n" foo
    I formatted the string: foo
    ```
    * Sequences starting with the _%_ char are called conversion specifications.
    * Several optional components may be added to the conversion specifier to adjust its output. Complete conversion specification may consist of the following:
    ```
    %[flags][width][.precision]conversion_specification
    ```
 



 