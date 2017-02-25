Given a \<keyword\> this script searches the database for any projects where the keyword exists in the project name or description. The search is case insensitive. The matching projects will be output separated by new line characters as follows:

```Bash
<project id>   <project name>
```


```Bash
usage: projectsearch.py [-h] [--log {DEBUG,INFO,WARNING,ERROR,CRITICAL}]
                        [--homedir HOMEDIR] [--version]
                        keyword

              Version 0.3.0

              Given a <keyword> this script searches the database for any
              projects where the keyword exists in the project name or
              description. The search is case insensitive. The matching
              projects will be output separated by new line characters
              as follows:

              <project id>   <project name>

              If no project matches the <keyword> is found this program will
              output to standard error the message 'No matching projects found'
              and exit with value 1.

              If there is an unknown error this program will output a message
              and exit with value 2.

              If /home/churas/.ncmirtools.conf
              is missing then this program will output a message and exit
              with value 3.

              Example Usage:

              projectsearch.py 'yo'
              2033 yo project
              2047 you better believe it

              NOTE:

              This script requires a configuration file which contains
              the information to connect to the database.

              For this account the file should be located here:
              /home/churas/.ncmirtools.conf

              and should have the following format:

              [postgres]
              user = <database username>
              password = <database password>
              port = <database port ie 5432>
              host = <database host>
              database = <database name>

              

positional arguments:
  keyword               keyword to search for in name or description of
                        project

optional arguments:
  -h, --help            show this help message and exit
  --log {DEBUG,INFO,WARNING,ERROR,CRITICAL}
                        Set the logging level (default WARNING)
  --homedir HOMEDIR     Sets alternate home directoryunder which the
                        .ncmirtools.conf is loaded (default ~)
  --version             show program's version number and exit
```



***Example usage:***

```Bash
$ projectsearch.py funss
No matching projects found
$
```