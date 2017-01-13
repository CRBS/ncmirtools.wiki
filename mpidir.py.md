The **mpidir.py** command takes a Microscopy Product Id and returns a directory path(s) matching the id. The tool finds the directory path by searching the filesystem.


```Bash
usage: mpidir.py [-h] [--log {DEBUG,INFO,WARNING,ERROR,CRITICAL}]
                 [--prefixdir PREFIXDIR] [--version]
                 mpid

              Version 0.3.0

              Outputs the directory, or directories where the given
              <mpid> or Microscopy id resides on the filesystem.

              If multiple directories match they will be output separated by
              newline character.

              If no path matching <mpid> is found this program will output
              to standard error the message 'Directory not found' and
              exit with value 1.

              If there is an error this program will output a message and
              exit with value 2.

              Example Usage:

              mpidir.py 165422

              

positional arguments:
  mpid                  Microscopy id to look for on the file system

optional arguments:
  -h, --help            show this help message and exit
  --log {DEBUG,INFO,WARNING,ERROR,CRITICAL}
                        Set the logging level (default WARNING)
  --prefixdir PREFIXDIR
                        Defines the search path. Normally this does not need
                        to be adjusted. This script converts <VOLUME_ID> and
                        <PROJECT_ID> into wildcards which can be any value and
                        <MP_ID> is the value that will be matched to the mpid
                        value set on the command line. (default /ccdbprod/ccdb
                        prod<VOLUME_ID>/home/CCDB_DATA_USER.portal/CCDB_DATA_U
                        SER/acquisition/project_<PROJECT_ID>/microscopy_<MP_ID
                        >
  --version             show program's version number and exit
```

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