To compile c program
cc file_name -o output_exe_name

Makefile
* It must use tabs
* $(CC) var that make expands to cc by default
* -Wall stands for "all Warnings" and gets the compiler to show you warnings
* -Wextra and -pedantic turn on more warnings
* -std=c99 exact c version

# Steps for Text Editor
## Raw Mode
Default Terminal mode is Canonical/Cooked mode. Here the input is sent to prog when Enter is pressed
<termios.h> is used to control the behavior of terminal

STDIN_FILENO is a macro defined in <unistd.h>. At least for a POSIX compliant system, it's not just "almost certainly 0"; it's required to be defined as 0. Similarly, STDOUT_FILENO is 1 and STDERR_FILENO is 2. - [SO](https://stackoverflow.com/questions/15102992/what-is-the-difference-between-stdin-and-stdin-fileno#comment47118849_15103365)

&= is BITWISE AND

## Raw input and output
Display the cursor -> abAppend(&ab, "\x1b[?25h", 6),
* Read the input from user
  * This is done via mapping the ascii values of keys 
* Once a keypress is detected, we clear the entire screen 
* Get window size via <sys/ioctl.h>
* Since we are writing on the screen after every keypress we do not make to make small writes, instead we will do a single big write using Append Buffer. In case of multiple write, there can be flicker effect.


****