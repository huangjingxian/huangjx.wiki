# About Python2 environment
Today I want to write something about the python2 environment on Mac, which is a huge problem and sometimes disastrous.
It starts when I tried to install Cython for python2. I used

> pip install cython

There was no error or warning. But I could’t import Cython. It always shows:

> No module named “Cython”


And After searching google, I realize it was because I didn’t set the environment path for python2.

The methods are

Method1:(short term)
Type:
> import sys
> sys.path.append(“/home/me/mydir”)

in python2 program.

Method2:(short term)
Type:
> PYTHONPATH="/Me/Documents/mydir:$PYTHONPATH"

> export PYTHONPATH

in the command line.

Method3:(long term)
Open 
> ~/.bash_profile

and type：

> PATH="/Me/Documents/mydir:$PYTHONPATH"

> export PYTHONPATH

Then reboot or type 
> source ~/.bash_profile

This method has a side effect， that is whenever you want to use python, you have to first type
> unset PYTHONPATH

To be concise, in my computer(MacOS), the path is `/usr/local/lib/python2.7/site-packages`
