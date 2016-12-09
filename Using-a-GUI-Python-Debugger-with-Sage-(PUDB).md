# Introduction 

The [PUDB Python debugger](https://pypi.python.org/pypi/pudb) provides a colorful ncurses-based "text-GUI" debugger that can be called by the local Sage python interpreter to debug Python scripts that interface with built-in Sage functions and types. In this tutorial, we provide a small sample script that interfaces with Sage and detail howto debug with PUDB in this case. The separate non-math-related tutorial for PUDB located at [this link](http://heather.cs.ucdavis.edu/~matloff/pudb.html) is a primary reference here, though we only reproduce the highlights of that full introduction to PUDB in this tutorial. We also cover installation of the PUDB module with the separate local Python that comes bundled with Sage in the next section, which is somewhat different than installing the module with a package-manager such as `apt`. Another video tutorial giving a concise overview of the PUDB debugger is found at [this link](https://vimeo.com/5255125). 

# Installation of PUDB in Sage

The actual installation of the PUDB module in Python is straightforward once you know a couple of tricks about how the Sage shell can be used to install new packages in its own local chroot-like environment. In particular, assuming you have the OpenSSL development libraries installed on your system (try `apt-get install libssl-dev` on a Debian variant Linux box), we can issue the following commands in sequence to get Sage's local Python to recognize the PUDB add-on: 

     $ sage -i openssl
     $ sage -f python2
     $ sage -sh
     (sage-sh) pip install --upgrade pip
     (sage-sh) pip install pudb
     (sage-sh) exit

This method also works to install other Python add-on modules into Sage's Python, for example, such as the useful `memory_profiler` module that is not yet installed in Sage by default. To verify that the install of PUDB is working correctly, consider any fairly simple Python script `test-script.py` and then issue the following command: 

     $ sage -python -m pudb test-script.py

This should bring up the colorful vim-like ncurses interface to our new GUI debugger for Sage. To exit this screen, type *q* and navigate to the `< Quit >` link to leave the application (more on these shortcuts in the next sections). As of the current moment a support request is active to have PUDB automatically installed for use with the fullscreen terminal application on the SMC.

Another convenience when using the long sage `-python` command is to add an alias to your local `~/.bashrc` file using the next commands. 

     $ echo "alias sage-debug='sage -python -m pudb'" >> ~/.bashrc
     $ source ~/.bashrc

Then PUDB can be run on our sample test script from above by typing `sage-debug test-script.py` from within your terminal. Additional information on customizing PUDB with themes, hacks, and including other add-ons to PUDB itself (such as a custom "stringifier" for displaying variables) are detailed in the following blog posts: 
* [PuDB, a better Python debugger](https://asmeurersympy.wordpress.com/2010/06/04/pudb-a-better-python-debugger/)
* [Hacking PuDB: Now an even better Python debugger](https://asmeurersympy.wordpress.com/2011/08/08/hacking-pudb-now-an-even-better-python-debugger/)

# An Example Program

.python.py
[source,python]
----
# i just wrote a comment in python
# and maybe one more
----

## Core Features of PUDB

### Shortcut Keys 

### Setting Breakpoints

## Configuration of PUDB

### Line Numbers 

### Configuring Printed Variable Representations

# Other Sage Debugging Links