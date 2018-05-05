# Welcome to the Command-Line-Notes wiki!
This repo is for storing my notes about the Linux command line for quick reference and revisitation of topics and concepts learnt.  
  
**Table of Contents**  

[1. What Exactly is The Shell?](#shell)  
[2. Moving around using the Command Line] (#moving around)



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
    * There are a number of ways in which the prompt string can be modified and configured. You also can have different prompt strings based on different directories etc. through an if statement or some other structure in your .bash_profile or some other shell script.
    * Most common customization may be changing the color of the prompt string.
* _**Commands**:_ `date`, `cal`, `df` (shows free space on disk drives), _free_ (shows amount of free memory), _exit_ (to close terminal emulator)
* _Virtual terminal_ or _virtual consoles_ are the terminal sessions running behind the GUI. _What do these do?_

## 2. Moving around using the Command Line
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


 
