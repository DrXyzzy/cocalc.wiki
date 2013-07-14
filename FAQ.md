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