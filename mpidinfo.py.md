Given a Microscopy Product Id this tool outputs information the corresponding Microscopy Product from the database.

```Bash
$ mpidinfo.py --help
usage: mpidinfo.py [-h] [--log {DEBUG,INFO,WARNING,ERROR,CRITICAL}]
                   [--homedir HOMEDIR] [--version]
                   mpid

              Version 0.3.0

              Given a <mpid> this script searches the database for
              a Microscopy Product that has this <mpid>.
              The matching Microscopy Product will be output in this format

              Id: <mpid>

              Image Basename:

                 <image basename>

              Notes:

                 <notes>

              If no Microscopy Product matches the <mpid> is found this
              program will output to standard error the message
              'No matching Microscopy Product found'
              and exit with value 1.

              If there is an unknown error this program will output a message
              and exit with value 2.

              If /etc/ncmirtools.conf, /home/churas/.ncmirtools.conf
              is missing then this program will output a message and exit
              with value 3.

              Example Usage:

              mpidinfo.py 123

              Id: 123

              Image Basename:

                 foo

              Notes:

                 some notes

              NOTE:

              This script requires a configuration file which contains
              the information to connect to the database.

              For this account the file should be located in one of these
              paths:

              /etc/ncmirtools.conf, /home/churas/.ncmirtools.conf

              and should have the following format:

              [postgres]
              user = <database username>
              password = <database password>
              port = <database port ie 5432>
              host = <database host>
              database = <database name>

              

positional arguments:
  mpid                  Microscopy product id (must bean int less then 2^31)

optional arguments:
  -h, --help            show this help message and exit
  --log {DEBUG,INFO,WARNING,ERROR,CRITICAL}
                        Set the logging level (default WARNING)
  --homedir HOMEDIR     Sets alternate home directory under which the
                        .ncmirtools.conf is loaded (default ~)
  --version             show program's version number and exit
```