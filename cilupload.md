[cil]: http://www.cellimagelibrary.org
[putty]: https://www.chiark.greenend.org.uk/~sgtatham/putty/
[paramiko]: http://www.paramiko.org/
[openssh]: https://www.openssh.com/

This **prototype** tool, invoked with [ncmirtool.py](ncmirtool.py), enables a user to submit data to [Cell Image Library (CIL)][cil]. 

**Example usage:**

```Bash
ncmirtool.py cilupload ~/mydata.tar.gz
Success: True
Id: 128
Destination path: /home/foo/mydata.tar.gz
Bytes transferred: 453948089
Duration in seconds: 40
Error Message: None
```

**How to use:**

```Bash
usage: ncmirtool.py cilupload [-h] [--homedir HOMEDIR] data

         This tool uploads a file to the Cell Image Library (CIL).
         This tool then outputs an ID registered with the CIL upon success.

         When run this script will output the following to standard out
         for a successful run with a zero exit code:

         Success: True
         Id: <CIL Id>
         Destination path: <Path on remote server where file was uploaded>
         Bytes transferred: <Number bytes transferred>
         Duration in seconds: <Number of seconds transfer took>
         Error Message: <'None' upon success otherwise an error message>

         Upon failure a non-zero exit code will be returned and log
         messages will be output at ERROR level denoting the problems along
         with an Exception.

         WARNING: This implementation does not check if file has been uploaded
                  already and will proceed to overwrite the file on the remote
                  server and request a new CIL id via the REST service.

         NOTE:

         This script requires a configuration file which contains
         information on what data to sync to where

         Unless overriden by --homedir flag, the configuration file
         is looked for in these paths with values in last path
         taking precedence:

         /etc/ncmirtools.conf, $HOME/.ncmirtools.conf

         The configuration file should have values in this format:

         [ciluploader]

         private_key             = <path to private ssh key>
         private_key_passphrase  = <private ssh key passphrase>
         username                = <ssh username>
         host                    = <remote CIL server>
         destination_dir         = <remote CIL directory>
         resturl                 = <REST url service>
         restusername            = <user login for rest service>
         restpassword            = <user password for rest service>

         NOTE: If private key does not need a password just comment out
               or omit private_key_passphrase parameter from configuration.

               Also note, if private key password is put in configuration
               file be sure to restrict read access.

               Example: For Linux if file is in home directory:
               chmod 0600 ~/.ncmirtools.conf

         Example:

         [ciluploader]
         private_key             = /home/foo/.ssh/mykey
         private_key_passphrase  = 12345
         username                = ciluploader
         host                    = cilupload.foo.invalid
         destination_dir         = /home/ciluploader/uploads
         resturl                 = http://cilrest.crbs.ucsd.edu
         restusername            = cilrestuser
         restpassword            = 67890

positional arguments:
  data               Data file to upload, can be any file

optional arguments:
  -h, --help         show this help message and exit
  --homedir HOMEDIR  Sets alternate home directory under which the
                     .ncmirtools.conf is loaded (default ~)
```

### NOTES for Windows users

cilupload uses [Paramiko][paramiko] for upload and this tool requires [openssh][openssh] key files. If you are using [Putty][putty] keys a converted copy of the key must be created. Notes about this can be found here:

https://stackoverflow.com/questions/8382847/how-to-ssh-connect-through-python-paramiko-with-public-key
