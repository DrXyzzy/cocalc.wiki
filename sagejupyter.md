# Jupyter and Sage on SageMathCloud

**Remember:** if you don't find what you need, or if you'd like to ask a question, then please email [help@sagemath.com](mailto://help@sagemath.com) at any time. We'd love to hear from you! Please include a link (the URL address in your browser) to any relevant project or document, as part of your email.

#### Two Ways of Using Jupyter Processes:

SageMathCloud lets you use back-end Jupyter processes, or _kernels_, such as the languages Python and R, from both Jupyter notebooks and Sage worksheets.

Note: Running Jupyter kernels from a Sage Worksheet is also known as "the Sage worksheet Jupyter bridge."

#### List of Questions:
* Questions about Jupyter notebooks
   * [I want to use a Jupyter Notebook (with Sage support)](#ipython-nb)
   * [I want to use my own copy of Jupyter, which is part of my own Python stack](#own-ipython)
   * [I want to install the cite2c Jupyter extension, so I can use Zotero](#cite2c)
   * [How do I use Asymptote for vector graphics in a Jupyter notebook?](#asymptote)
   * [How can I install Jupyter's nbextensions configurator?](#nbextensions)
   * [How can I customize the default Jupyter kernel or template?](#template)
* Questions about Running Jupyter kernels from a Sage Worksheet
   * [How do I start a Jupyter kernel?](#starting-kernel)
   * [What features are supported?](#features)
   * [How can I get help on running a Jupyter kernel from a Sage worksheet?](#get-help)
   * [Are there any known issues with running a Jupyter kernel from a Sage worksheet?](#known_issues)
   * [What Jupyter kernels are pre-installed?](#pre-install-kernel)
* Questions about both interfaces for Jupyter kernels
   * [How can I add my own Jupyter kernel?](#jupyterownkernel)
   * [I want to XXX, but I don't see XXX above](#fundamental-theorem)

### <a name="ipython-nb" /> Question: I want to use a Jupyter notebook (with Sage support)

Click "+New", then enter a filename and click `Jupyter Notebook`.   This is a complete rewrite from scratch of the classical Jupyter notebook for SageMathCloud, but enhanced with realtime synchronization that supports multiple simultaneous editors, a TimeTravel slider that lets you browse everything you have done in the notebook, and [much much more](http://blog.sagemath.com/jupyter/2017/05/05/jupyter-rewrite-for-smc.html).

It is possible to switch to the classic Jupyter client any time you have a notebook open. Click the button labeled "Classic Notebook..." just to the right of "TimeTravel" in the notebook. The notebook will be displayed using the classic Jupyter client. Similarly, in the classic Jupyter client, there is a button "Modern Notebook..." at the right end of the toolbar allowing you to switch to the new client. The Modern/Classic Notebook setting will apply to other notebooks in your project as well.

It is also possible to run a standard Jupyter notebook server (no sync, not integrated into the cloud) by going to project settings and clicking on the link labeled "Plain Jupyter Server".   Collaborators on your project can securely use the Jupyter notebook server by visiting this link, but nobody else can.

If you want to make a Jupyter notebook that supports Sage, select the SageMath kernel (in the menu, select
Kernel --> Change kernel).  This will import the Sage library and enable the preparser.

### <a name="own-ipython"/> Question: I want to use my own copy of Jupyter, which is part of my own Python stack

You can install *any* version of Python you want into your own project -- just download and build it locally, and install Jupyter (and whatever you want) into it. Then, make a directory "bin" in the home directory of your project and put a symlink to your ipython there, e.g.,

    cd ~/bin/
    ln -s /path/to/your/ipython .

In project settings, restart your project server (just to be sure), then make sure that when you type "ipython" on the command line, you get *your* Jupyter. Then clicking on existing Jupyter notebooks or creating new ones (through the graphical user interface) should use *your* copy of Jupyter.  It just uses the "Jupyter" that is in the path, since ipython-notebook just sets up some options and runs "ipython notebook." (Look at ~/.smc/ipython-notebook .)

### <a name="cite2c" /> Question: I want to install the cite2c Jupyter extension, so I can use  Zotero

**NO LONGER SUPPORTED: WILL NOT WORK (except maybe with "Plain Jupyter Server" -- see above)**

**Note:** Due to some unfriendly users launching attacks from SageMathCloud, you must [pay to enable](https://cloud.sagemath.com/policies/pricing.html) internet access from within your project in order to access online resources like GitHub.

Do the following in a terminal:

    git clone https://github.com/takluyver/cite2c.git && cd cite2c && sage install.py

Now when you open a Jupyter notebook, there will be two new buttons at the end of the button bar, which will let you insert citations.

### <a name="asymptote"> Question: How do I use [Asymptote](http://asymptote.sourceforge.net/) for vector graphics in a Jupyter notebook?

**NO LONGER SUPPORTED: WILL NOT WORK (except maybe with "Plain Jupyter Server" -- see above)**

You can copy the file at this link [Examples of drawing scientific diagrams with Asymptote in IPython notebook](http://nbviewer.jupyter.org/github/azjps/ipython-asymptote/blob/master/examples/asymptote_magic_examples.ipynb) into your SMC project and run it.

Notes:

1. You may get the message, `UserWarning: %install_ext is deprecated` on installing the IPython magic extension in the first cell. You can still run the rest of the notebook.
1. To avoid `freeglut (asy): failed to open display ''` error when calling `show()`, add file `config.asy` to the directory with the notebook, with these two lines:
```
import settings;
offscreen=true;
```

### <a name="nbextensions" /> Question: How can I install Jupyter's nbextensions configurator?

**NO LONGER SUPPORTED: WILL NOT WORK (except maybe with "Plain Jupyter Server" -- see above)**

You can install it in your own project. For that, you need internet access enabled or somehow upload the code into your project. Then, install it like this in a terminal (create a new file `terminal.term`)

     pip install --user --no-deps jupyter_nbextensions_configurator
     jupyter nbextensions_configurator enable --user

and restart the Jupyter server in SMC

    smc-jupyter restart

Then, in order to see the configurator, you have to open an ipynb file. Click on the the "About" button in the top right click on the link there to open the version of jupyter without the synchronization. There, either go to the main page or the one dedicated for the nbextensions. The URL looks like this:

    https://cloud.sagemath.com/<your_project_id>/port/jupyter/nbextensions

### <a name="template" /> Question: How can I customize the default Jupyter kernel or template?

Overall, your default kernel will be whatever kernel you last explicitly selected.

You can also create templates for files in a given project to customize how your initial Jupyter notebooks all look (and what kernel they use) in a given project.  Just make a file `~/templates/linux/default.ipynb`.  For example, do this in a terminal:

```
cd; mkdir -p templates/linux/; open templates/linux
```

then create a file `default.ipynb`.     Set the kernel to anything you want, and save the file.  
Now any jupyter notebook you create will have that kernel.   Of course, you can further customize this file however you want.  The same templates work for any file type, by the way.

See https://github.com/sagemathinc/smc/issues/424

### <a name="starting-kernel" /> Question: How do I start a Jupyter kernel in a Sage Worksheet

For a quick reminder, sample code is available for opening an Anaconda3 session. In the Sage worksheet toolbar, select **Modes > Jupyter bridge**.

Use the `jupyter` command to launch any installed Jupyter kernel  from a Sage worksheet
```
py3 = jupyter("python3")
```
After that, any cell that begins with `%py3` will send statements to the Python3 kernel that you just started. If you want to draw graphics, there is no need to call `%matplotlib inline`.

```
%py3
print(42)

import numpy as np; import pylab as plt
x = np.linspace(0, 3*np.pi, 500)
plt.plot(x, np.sin(x**2))
plt.show()
```

You can set the default mode to be your Jupyter kernel for all cells in the worksheet: after putting the following in a cell, click the "restart" button, and you have an anaconda worksheet.

```
%auto
anaconda3 = jupyter('anaconda3')
%default_mode anaconda3
```

Each call to jupyter() launches its own Jupyter kernel, so you can have more than one instance of the same kernel type in the same worksheet session.

```
p1 = jupyter('python3')
p2 = jupyter('python3')
p1('a = 5')
p2('a = 10')
p1('print(a)')   # prints 5
p2('print(a)')   # prints 10
```

### <a name="features"/> Question: What kernel features are supported in Sage worksheets?

The features listed below are demonstrated in sample worksheets at [https://github.com/sagemath/cloud-examples/tree/master/sagews-jupyter](https://github.com/sagemath/cloud-examples/tree/master/sagews-jupyter).

1. Help, with list of available kernels: `jupyter?`.
1. Execution count: `[n]: 'XYZ'`.
1. `pwd`
1. `ls` with color-coded output
1. Plot to png.
1. Plot to image/svg+xml.
1. Display image from local file or URL.
1. Ignore python prompt markers.
1. Error output with ansi colors.
1. Non-blocking output.
1. Function docstring with ansi colors.
1. Long docstring and `magic` output to scrolling div.
1. Markdown, including inline and display MathJAX.
1. Embed Youtube video.
1. Embed web page from external site.
1. LaTeX output from Math() and Latex() objects.
1. Play audio from local file.
1. Play audio from generated data.
1. Autocompletion, if supported by jupyter kernel - tested with Python, R, and bash.

### <a name="get-help" /> Question: How Can I get help on running a Jupyter kernel from a Sage worksheet?

You can get a version of this help message from within a Sage worksheet, regardless of default mode, with

```
%sage
jupyter?
```

### <a name="known_issues" /> Question: Are there any known issues with running a Jupyter kernel from a Sage worksheet?

1. Raw input hangs the worksheet: `a = raw_input("type here: ")`.
1. If `default_mode` is enabled for the jupyter mode and a cell starts with a jupyter magic command, the cell needs to start with a comment or mode decorator, or the jupyter magic will be interpreted as a sagews mode.
1. Long docstring and `magic` create scrollable div, but there is no close button.
1. If the jupyter kernel crashes, it must be restarted manually.
1. `%load somefile` - hangs the .sagews
1. Embedded youtube widget is rendered multiple times.
1. ipywidgets are not supported.
1. `jupyter?` calls \_get_doc() three times

### <a name="pre-install-kernel" /> Question: Which Jupyter kernels are pre-installed?

From any Sage worksheet cell, just type the following to get a full and up-to-date listing.
```
%sage
print(jupyter.available_kernels())
```

### <a name="jupyterownkernel" /> Question: How can I add my own Jupyter kernel?

Jupyter Kernels are small JSON files, telling the Jupyter notebook what program to start, in order to communicate with the actual kernel that holds your working session and executes your code.
To install your own, they need to go into the directory:

    $HOME/.local/share/jupyter/kernels/[name_of_your_kernel]/kernel.json

For example, this is the content of `kernel.json` file is running Anaconda Python 3:

```javascript
{
 "display_name": "My Anaconda (Python 3)",
 "argv": [
  "/projects/anaconda3/bin/python3",
  "-E",
  "-m",
  "ipykernel",
  "--matplotlib=inline",
  "-f",
  "{connection_file}"
 ],
 "language": "python",
 "env":{
    "LD_LIBRARY_PATH" : "/projects/anaconda3/lib",
    "PYTHONPATH" : "/projects/anaconda3/lib/python3.5:/projects/anaconda3/lib/python3.5/site-packages",
    "PYTHONHOME" : "/projects/anaconda3/lib/python3.5"
 }
}
```

Once that file is there, click the reload button (top right of the Jupyter notebook) to let it search for kernels and find your configuration.
For more information, read [Jupyter Kernel Specs](https://jupyter-client.readthedocs.io/en/latest/kernels.html#kernel-specs)


### <a name="fundamental-theorem"/> Question: I want XXX, but I don't see XXX above.

Do not hesitate to email THE LINK TO YOUR PROJECT to help@sagemath.com or <https://groups.google.com/forum/?fromgroups#!forum/sage-cloud>


[![Analytics](https://ga-beacon.appspot.com/UA-34321400-3/wiki/sagejupyter)](https://github.com/igrigorik/ga-beacon)