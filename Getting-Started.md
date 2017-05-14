# Introduction
pyand should be pretty intuitive in use, and a brief look at the python source should reveal the functions available. That said, if you're not too comfortable with Python code or if reading code in general just isnt your thing, you can follow this neat little guide to learn the ropes.

# Lets make sure this thing works
So, I am gonna go ahead and assume that you've managed to install pyand on your system. If you havent done so yet, you can find the instructions [in the README](https://github.com/Zyg0te/pyand/blob/master/README.rst). 

Now load up your Python shell and let see if you can import the library
```python
>>> from pyand import ADB, Fastboot
>>> adb = ADB()
>>> fb = Fastboot()
```

If you managed to run the above code without errors, then you should be good to go. Remember that if your adb and/or fastboot executable is not in your PATH, you will have to specify it when you instantiate the object. If the path is incorrect then you'll get an error telling you so.
```python
>>> adb = ADB("/home/blah/Android-stuff/adb")
[-] adb executable not found
```

I recommend taking the time to put the platform-tools directory in the SDK in your $PATH as it will save you a lot of typing.