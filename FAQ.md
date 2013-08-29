### Question: I would like that all of my worksheets know where to find a given module that I write or install.

Put an executable file with this content in $HOME/bin/sage:

    #!/usr/bin/env bash
    SAGE_PATH=$HOME/NEW_MODULE /usr/local/bin/sage "$@"

You could do this by making a new directory called bin, then a new
file in there called "sage".  Then in the terminal type the following
to make "sage" executable.

      cd; cd bin; chmod +x sage

This is also the file "sage" attached to this message.

Then restart the worksheet server by going project settings and
clicking "Restart --> Worksheet server".

Now any newly (re-)started worksheet will run with the above modified
SAGE_PATH.  Since SAGE_PATH is added to PYTHONPATH when Sage starts,
this does what you want.

Obviously, I plan to add a simple way to do something equivalent to the above, by filling in some settings box in the UI.  I'll update this FAQ entry once I do that.

(From Nathan Dunfield) Another approach, which also works now and doesn't require the custom "$HOME/bin/sage", is to use <http://docs.python.org/2/install/#alternate-installation-the-user-scheme>

That is, one installs a module with "sage -python setup.py install --user" and it's dumped into 

       $HOME/.local/lib/python2.7/site-packages

This is location is searched automatically by Sage's Python without any intervention on the part of the user.  (However, I did have to restart the worksheet server to access newly installed modules from a worksheet.)  One can also put modules into the user's site-packages by hand and Sage will find them.  



### Question: In the standard sage notebook there is a checkbox to switch on the typesetting of maths.  How do I turn on typesetting of math output in the Sagemath cloud?

Turn it on with

    typeset_mode(True)

and off with

    typeset_mode(False)

Putting

    %auto
    typeset_mode(True)

at the top of a worksheet will make this automatic.

### Question: I'm using the vim pentadactyl plugin, and the editor isn't working.

The [Pentadactyl plugin](https://addons.mozilla.org/en-us/firefox/addon/pentadactyl/) is not compatible with the [Codemirror](http://codemirror.net/) editor in the Sagemath Cloud.  You can disable Pentadactyl for a particular page, perhaps by pressing Control+Z.   The Sagemath Cloud has it's own Vim bindings for worksheets and editing files; to enable it, go to setting (click the gear by your name in the upper right), then select Vim next to Editor --> Bindings. 

### Question: I want to browse and view (or edit) files outside of my project's home directory.

You can make a symbolic link to the root of the filesystem by typing

     ln -s / root

Now you can explore the complete filesystem.  Note that there many files that you can only read and not write.


### Question: I would like to use Emacs in a Terminal on Chrome.  Help!

Chrome absolutely doesn't allow normal web applications to intercept certain keystrokes, which
makes Emacs-in-a-terminal horrible.   E.g., Ctrl-N brings up a new window, instead of going
to the next line!   (It is possible to eventually get around this by creating a Chrome extension,
but I haven't done this yet.)   In the meantime, you can [install the Sagemath Cloud
chrome app](https://chrome.google.com/webstore/detail/the-sagemath-cloud/eocdndagganmilahaiclppjigemcinmb) from the app store or on linux, type
`google-chrome --app=https://cloud.sagemath.com`
to local the website as an app (if you use chromium instead, type
`chromium-browser --app=https://cloud.sagemath.com`).

This is not a completely solution since in some cases,
control-shift-minus and control-shift-plus still zoom in and out (on ChromeOS they
zoom the entire desktop -- every window, all icons, the time, etc., in and out!).
This is a major problem, because control-shift-minus is "undo" in emacs.
The workaround I currently use is to put this in my .emacs file, and instead
type "alt-u" for undo:

    (define-key esc-map "u" 'undo)

Note that undo is also available by default through other key bindings, like C-x u and C-/. (Execute "M-x where-is undo".) So there are other options available.


### Question: I want to use my own Sage binary (takes 2 minutes)

Get the link address for the latest Ubuntu 12.04 64-bit binary from <http://boxen.math.washington.edu/home/sagemath/sage-mirror/linux/64bit/> and do this in a Terminal (for Sage-5.11 right now), which should take less than 10 seconds:
    
    wget http://boxen.math.washington.edu/home/sagemath/sage-mirror/linux/64bit/sage-5.11-linux-64bit-ubuntu_12.04.2_lts-x86_64-Linux.tar.lzma
    
Then do this, which should take about 2 minutes (since it extracts over 70,000 files!):

    time tar xf sage-5.11-linux-64bit-ubuntu_12.04.2_lts-x86_64-Linux.tar.lzma
    mv sage-5.11-linux-64bit-ubuntu_12.04.2_lts-x86_64-Linux sage-5.11

Finally, type

    cd; mkdir -p bin; cd bin; ln -sf ~/sage-5.11/sage .

See the discussion about worksheet servers in the next FAQ question below.  Also, now that you have your own copy of Sage, you can change anything in Sage!  Do so, send us patches, etc.  See  <http://www.sagemath.org/doc/developer/> for step-by-step instructions.

### Question: I want to use my own custom built-from-source copy of Sage (takes an hour)

Open a Terminal.  Grab the source tarball (which takes maybe 5 seconds to download).  For example, to get a recent beta

    wget http://sage.math.washington.edu/home/release/sage-5.12.beta3/sage-5.12.beta3.tar

You can browse http://sage.math.washington.edu/home/release/ to find recent releases and testing versions.
To build, do the following in your terminal (no need to worry about screen or tmux, of course, since sessions are persistent even if your browser leaves), and check back in about 50 minutes:

    tar xvf sage-5.12.beta3.tar; cd sage-5.12.beta3; export MAKE="make -j8"; make

After doing that, do this in the terminal:

    cd; mkdir -p bin; cd bin; ln -s ~/sage-5.12.beta3/sage .

Then restart your worksheet server (in project settings).  Then for that project, you'll have your own 100% customizable copy of Sage; and moreover, when I upgrade the system-wide Sage, your project isn't impacted at all -- that sort of stability is a major win for some people.   This also uses little extra disk space in my backups/snapshots, because of de-duplication.   You can of course also install any custom packages you want into this copy of Sage.   You can also help improve Sage: <http://www.sagemath.org/doc/developer/>

**Important:** Whenever you change Python code installed in that copy of Sage, you may have to restart the worksheet server and any running worksheets.  This is inconvenient, but is necessary because the worksheet server starts one copy of Sage, then *forks* off additional copies each time you open a new worksheet, which greatly reduces the time from when you open a worksheet until it actually starts computing things.

### Question: I want to use the IPython notebook

I have not yet made it so you can trivially use IPython with projects *yet*.  However, it is still possible to securely use the IPython notebook from the Sagemath cloud via reverse port forwarding, as follows.  First, install IPython + prerequisites. Start the notebook:

    ipython notebook --no-browser

Read off the address at which it is served, e.g. `http://127.0.0.1:8888/`. Reverse forward this port to your server (from another terminal on cloud.sagemath):

    ssh -R 8888:localhost:8888 my_server.com

The above step will only work if reverse port forwarding is allowed on my_server.com, which is likely not the default; if you see the error `Warning: remote port forwarding failed for listen port 8888`, then you'll have to change your server configuration. 

Then from your *local* computer, forward your local port to `myserver.com`:

    ssh -L 8888:localhost:8888 my_server.com

Point your browser to `http://127.0.0.1:8888/` and you can use the IPython notebook, but with full access to your cloud project.  You can edit files in the cloud and run them from the IPython notebook, etc. 

### Question: I want to XXX, but I don't see XXX above.

Do not hesitate to email wstein@gmail.com or <https://groups.google.com/forum/?fromgroups#!forum/sage-cloud>