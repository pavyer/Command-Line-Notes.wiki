1. `cat -et [file]` the `-t` option shows the tab char as `^I` and not sure but `-e` option shows the other invisible chars in the file  

2. `tail +2 [file]` display all lines in file starting from line 2. This is one of the most awesome and useful options I've come across. Gives you the ability to choose lines from any range within a file.
Say I wanted to choose lines 54 to 63 in a file then I can do: `tail +54 [filename] | head -10`.  