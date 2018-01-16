[six]: https://pypi.python.org/pypi/six/
[pip]: https://pypi.python.org/pypi/pip
**THIS PAGE MAY CONTAIN ERRORS AND OMISSIONS. INSTRUCTIONS BELOW COME WITH NO WARRANTY WHAT SO EVER AND WE DO NOT ASSUME ANY LIABILITY FOR ANY DAMAGES OR ISSUES THAT ARISE BY FOLLOWING THE INSTRUCTIONS BELOW. YOU HAVE BEEN WARNED.**


Mac OSX 10.10.2+ comes with Python, which is good and bad. The good is its already installed. The bad is [pip][pip] may not be installed and upgrading certain packages fail because Mac OS will not let the user overwrite system installed packages such as [six][six] library.

To install **ncmirtools** open a terminal and run the following commands (requires administrator access):

```Bash
sudo pip install ncmirtools
```

**If the above complains **pip** is missing then run this:**

```Bash
sudo easy_install pip
```

**Now try installing **ncmirtools** again**

```Bash
sudo pip install ncmirtools
```
If the above complains with permission denied errors, odds are [six][six] library could NOT be updated. 

**Run this (may not work):**

```Bash
sudo pip install ncmirtools --ignore-installed six
```

And if the above fails fall back to this:

```Bash
wget https://pypi.python.org/packages/b3/b2/238e2590826bfdd113244a40d9d3eb26918bd798fc187e2360a8367068db/six-1.10.0.tar.gz#md5=34eed507548117b2ab523ab14b2f8b55
tar -zxf six-1.10.0.tar.gz
cd six-1.10.0
sudo python setup.py install
```

**Finally this should work:**

```Bash
sudo pip install ncmirtools
```



