The **projectdir.py** command takes a project id and returns a directory path(s) matching the id. The tool finds the directory path by searching the filesystem.

Example usage on id that does not reside in filesystem:
```Bash
$ projectdir.py 12345
Directory not found
$
```