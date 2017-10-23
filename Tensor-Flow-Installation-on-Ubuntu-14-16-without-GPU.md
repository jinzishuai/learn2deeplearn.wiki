# Ref

https://www.tensorflow.org/versions/r0.10/get_started/os_setup.html#using-pip

# Python2 with pip

```
sudo apt-get install python-pip python-dev
export TF_BINARY_URL=https://storage.googleapis.com/tensorflow/linux/cpu/tensorflow-0.10.0-cp27-none-linux_x86_64.whl
sudo pip install --ignore-installed --upgrade $TF_BINARY_URL
```

Notes:
* This installation may take some time since it would build dependent packages from source
```
udo pip install --ignore-installed --upgrade $TF_BINARY_URL
...
Successfully installed tensorflow numpy protobuf mock wheel six setuptools funcsigs pbr
Cleaning up...
```
* We might end up with two different version of the same package installed from different sources. For example, numpy on Ubuntu-14.04 has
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
 

# Python-3 with pip on Ubuntu-16

```
apt-get install python3-pip python3-dev
pip3 install tensorflow
```

# Test of Installation

https://www.tensorflow.org/versions/r0.10/get_started/os_setup.html#test-the-tensorflow-installation

## Python-2
```
shi@shi-VirtualBox:~$ python
Python 2.7.6 (default, Jun 22 2015, 17:58:13) 
[GCC 4.8.2] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> import tensorflow as tf
>>> 
```
## Python-3
```
seki@seki-VirtualBox:~/src/learn2deeplearn/deeplearning.ai/C2.ImproveDeepNN/week3/tensorflow_assignment$ python3
Python 3.5.2 (default, Sep 14 2017, 22:51:06) 
[GCC 5.4.0 20160609] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import tensorflow as tf
>>> exit()
```