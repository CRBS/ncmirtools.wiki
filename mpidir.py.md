The **mpidir.py** command takes a Microscopy Product Id and returns a directory path(s) matching the id. The tool finds the directory path by searching the filesystem.

**Fake Example where path is returned:**

```Bash
$ mpidiry.py 555123
/ccdbprod/ccdbprod/home/CCDB_DATA_USER.portal/CCDB_DATA_USER/acquisition/project_0/microscopy_555123
$
```

**Example usage on id that does not reside in filesystem:**

```Bash
$ mpidir.py 12345
Directory not found
$
```