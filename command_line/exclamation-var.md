# Accessing arguments from the previous command

From [here](https://stackoverflow.com/questions/3371294/how-can-i-recall-the-argument-of-the-previous-bash-command)

`!!:n` where `n` is the 0-based position of the argument you want.

e.g.

```
# Source - https://stackoverflow.com/a/36654936
# Posted by Johntron, modified by community. See post 'Timeline' for change history
# Retrieved 2026-08-25, License - CC BY-SA 4.0

echo 'one' 'two'
# "one two"

echo !!:2
# "two"
```

The ! prefix is used to access previous commands.

Other useful commands:

 - `!$` - last argument from previous command
 - `!^` - first argument (after the program/built-in/script) from previous command
 - `!*` - all arguments from previous command
 - `!!` - previous command (often pronounced "bang bang")
 - `!n` - command number n from history
 - `!pattern` - most recent command matching pattern
 - `!!:s/find/replace` - last command, substitute find with replace
