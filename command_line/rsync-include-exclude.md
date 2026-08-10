# rsync

## Including specific files with rsync

### Copying certain files and directories recursively

Say you have a directory hierarchy and you want to replicate the directory
structure and copy some (e.g. pdf files), but not all the files within the
structure.
The first filter option includes any files ending in pdf. The second one is
required to include directories below the top one. Otherwise they would be
excluded by the last rule and would never be searched. When all the
sub-directories are included the last rule then excludes any file that doesn't
match the first rule (i.e. any file that isn't a pdf file)

```
rsync -avz --filter "+ *.pdf" --filter "+ */" --filter "- *" source:directory dest:directory
```

From [this question](https://unix.stackexchange.com/questions/2161/rsync-filter-copying-one-pattern-only) on Stack Exchange

## Archiving across different systems

The archive option `-a`, implies `-Dgloprt`
```
-D Also transfer device and special files.
-g Set the group name to match the source
-l Also transfer symbolic links
-o Set the user name to match the source, with similar matching logic as for -g
-p Set destination file or directory permissions to match the source when it is updated
-r recursive. If source designates a directory, synchronise the directory and the entire subtree connected at that point
-t times. Set destination file and directory modification time to match the source when it is updated or created
```
If the group name doesn't exist on the destination, the group number is used which can cause problems if that group id exists and isn't what you want the group setting to.

Solution:
Add `--no-group`

eg.
```
rsync -avz --no-group <source> <dest>
```
