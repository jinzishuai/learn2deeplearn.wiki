# Ref

https://www.tensorflow.org/versions/r0.10/get_started/os_setup.html#using-pip

# Python2 with pip

```
sudo apt-get install python-pip python-dev
export TF_BINARY_URL=https://storage.googleapis.com/tensorflow/linux/cpu/tensorflow-0.10.0-cp27-none-linux_x86_64.whl
sudo pip install --ignore-installed --upgrade $TF_BINARY_URL
```

## Note on numpy

If numpy is not installed or older version (as in Ubuntu-14.04), the pip command will automatically build it from source which might be time consuming.
```
udo pip install --ignore-installed --upgrade $TF_BINARY_URL
...
Successfully installed tensorflow numpy protobuf mock wheel six setuptools funcsigs pbr
Cleaning up...

```

### Ubuntu-14.04: two versions

```
shi@shi-VirtualBox:/usr/local/bin$ pip show numpy
---
Name: numpy
Version: 1.11.1
Location: /usr/local/lib/python2.7/dist-packages
Requires: 
shi@shi-VirtualBox:/usr/local/bin$ dpkg -l python-numpy
Desired=Unknown/Install/Remove/Purge/Hold
| Status=Not/Inst/Conf-files/Unpacked/halF-conf/Half-inst/trig-aWait/Trig-pend
|/ Err?=(none)/Reinst-required (Status,Err: uppercase=bad)
||/ Name                       Version            Architecture       Description
+++-==========================-==================-==================-==========================================================
ii  python-numpy               1:1.8.2-0ubuntu0.1 amd64              Numerical Python adds a fast array facility to the Python 
shi@shi-VirtualBox:/usr/local/bin$ 
```
It seems that the Ubuntu-14.04 version of numpy is too old so that pip will have to install its own version.

### Ubuntu-16.04

 

 

# Test of Installation

https://www.tensorflow.org/versions/r0.10/get_started/os_setup.html#test-the-tensorflow-installation

```
shi@shi-VirtualBox:~$ python
Python 2.7.6 (default, Jun 22 2015, 17:58:13) 
[GCC 4.8.2] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> import tensorflow as tf
>>> 
```