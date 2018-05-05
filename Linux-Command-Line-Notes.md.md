# Welcome to the Command-Line-Notes wiki!
This repo is for storing my notes about the Linux command line for quick reference and revisitation of topics and concepts learnt.  
  
**Table of Contents**  

[1. What Exactly is The Shell?](#Shell)


## 1. What Exactly is The Shell?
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
    * There are a number of ways in which the prompt string can be modified and configured. You also can have different prompt strings based on different directories etc. Through an if statement or some other structure in your .bash_profile or some other shell script.
    * Most common customization may be changing the color of the prompt string.
* _**Commands**:_ _date_, _cal_, _df_ (shows free space on disk drives), _free_ (shows amount of free memory), _exit_ (to close terminal emulator)
* _Virtual terminal_ or _virtual consoles_ are the terminal sessions running behind the GUI. _What do these do?_





 
