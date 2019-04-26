# Adding Color
Sometimes you want to add color or syntax highlighting to standard output
on the command line, to make things easier to read and thus easier to understand.

## Adding color to ls
> ls - list directory contents

The command `ls` supports color by adding the flag `--color=auto`. In full it
looks like: `ls --color=auto`. 

You can then check what colors will be used for specific file types by entering:
```
echo $LS_COLORS
```
More information on that [here](https://www.howtogeek.com/307899/how-to-change-the-colors-of-directories-and-files-in-the-ls-command/).

For more information on the `ls` command: `man ls`.

## Adding colors to grep
> grep - print lines that match patterns

You can add color to grep the same way as `ls` which is by adding the `--color=auto`
flag. Resulting in the full command: `grep --color=auto`

You can make these changes permanent by adding an 
[environment variable](https://en.wikipedia.org/wiki/Environment_variable) to your `.bashrc`: 
```
export GREP_OPTIONS='--color=always'
```

## Adding syntax highlighting to cat
> cat - concatenate files and print in the standard output

In this case the best way is to actually use a different package, 
[highlight](http://www.andre-simon.de/doku/highlight/highlight.php), which functions
similar to `cat` but adds syntax highlighting.

## Adding color to your command prompt
See [arch-wiki](https://wiki.archlinux.org/index.php/Bash/Prompt_customization).

## Adding color to pacman
> pacman - the main package manager for Arch Linux

To add colored output to pacman you just need to uncomment:
```
Color
```
In the `/etc/pacman.conf`.
