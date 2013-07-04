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

The [Pentadactyl plugin](https://addons.mozilla.org/en-us/firefox/addon/pentadactyl/) is not compatible with the [Codemirror](http://codemirror.net/) editor in the Sagemath Cloud.  You can disable Pentadactyl for a particular page, perhaps by pressing Control+Z

### Question: I want to the graphical browser to view files outside of my project home directory.

You can make a symbolic link to the root of the filesystem by typing

     ln -s / root

Now you can explore the complete filesystem.  Note that there many files that you can only read and not write.