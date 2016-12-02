The **projectdir.py** command takes a project id and returns a directory path(s) matching the id. The tool finds the directory path by searching the filesystem.

```Bash
usage: projectdir.py [-h] [--log {DEBUG,INFO,WARNING,ERROR,CRITICAL}]
                     [--prefixdir PREFIXDIR] [--version]
                     projectid

              Version 0.2.0

              Outputs the directory, or directories where the given
              <projectid> or Project id resides on the filesystem.

              If multiple directories match they will be output separated by
              newline character.

              If no path matching <projectid> is found this program will output
              to standard error the message 'Directory not found' and
              exit with value 1.

              If there is an error this program will output a message and
              exit with value 2.

              Example Usage:

              projectdir.py 2080

              

positional arguments:
  projectid             Project Id to look for on file system

optional arguments:
  -h, --help            show this help message and exit
  --log {DEBUG,INFO,WARNING,ERROR,CRITICAL}
                        Set the logging level (default WARNING)
  --prefixdir PREFIXDIR
                        Defines the search path. Normally this does not need
                        to be adjusted. This script converts <VOLUME_ID> and
                        <MP_ID> into wildcards which can be any value and
                        <PROJECT_ID> is the value that will be matched to the
                        projectid value set on the command line. (default /ccd
                        bprod/ccdbprod<VOLUME_ID>/home/CCDB_DATA_USER.portal/C
                        CDB_DATA_USER/acquisition/project_<PROJECT_ID>/microsc
                        opy_<MP_ID>
  --version             show program's version number and exit
```


**Example usage on id that does not reside in filesystem:**
```Bash
$ projectdir.py 12345
Directory not found
$
```