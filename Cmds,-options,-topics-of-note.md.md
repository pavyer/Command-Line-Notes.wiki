1. `cat -et [file]` the `-t` option shows the tab char as `^I` and not sure but `-e` option shows the other invisible chars in the file  

2. `tail +2 [file]` display all lines in file starting from line 2. This is one of the most awesome and useful options I've come across. Gives you the ability to choose lines from any range within a file.
Say I wanted to choose lines 54 to 63 in a file then I can do: `tail +54 [filename] | head -10`.  

## Links on bash parameters
1. https://www.ibm.com/developerworks/library/l-bash-parameters/index.html
2. http://www.linux-mag.com/id/844/
3. https://stackoverflow.com/questions/34057123/difference-between-and-when-passing-arguments-to-bash-function?noredirect=1&lq=1

## Links on the `shift` builtin cmd
1. https://stackoverflow.com/questions/10414391/shell-shift-procedure-what-is-this
2. http://tldp.org/LDP/Bash-Beginners-Guide/html/sect_09_07.html
3. https://unix.stackexchange.com/questions/174566/what-is-the-purpose-of-using-shift-in-shell-scripts

## Iteration over unknown number of arguments in a shell script
1. https://unix.stackexchange.com/questions/8524/how-do-i-prevent-expansion-when-i-use-a-pattern-as-argument-to-a-script
2. https://stackoverflow.com/questions/255898/how-to-iterate-over-arguments-in-a-bash-script
3. https://stackoverflow.com/questions/18367604/bash-script-looping-over-arguments?noredirect=1&lq=1

### List of files in dir in script:
1. https://stackoverflow.com/questions/2437452/how-to-get-the-list-of-files-in-a-directory-in-a-shell-script