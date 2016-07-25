# Jupyter and Sage

**Remember:** if you don't find what you need, or if you'd like to ask a question, then please email [help@sagemath.com](mailto://help@sagemath.com) at any time. We'd love to hear from you! Please include a link (the URL address in your browser) to any relevant project or document, as part of your email.

**List of Questions:**
* [How do I Start a Jupyter Kernel?](#starting-kernel)
* [What Features are Supported?](#features)
* [How Can I get Jupyter-related Help?](#get-help)
* [I want to use a Jupyter Notebook (with Sage support)](#ipython-nb)
* [Are there any Known Issues with Jupyter in SageMathCloud?](#known_issues)
* [I want to use my own copy of Jupyter, which is part of my own Python stack](#own-ipython)
* [I want to install the cite2c Jupyter extension, so I can use Zotero](#cite2c)
* [How do I use a Jupyter kernel from a Sage worksheet?](#jupyter-in-general)
* [How can I add my own Jupyter kernel?](#jupyterownkernel)
* [I want to XXX, but I don't see XXX above](#fundamental-theorem)

### <a name="starting-kernel" /> Question: How do I Start a Jupyter Kernel?

Use the `jupyter` command to launch any installed jupyter kernel  from a Sage worksheet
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
You can set the default mode to be your jupyter kernel for all cells in the worksheet: after putting the following in a cell, click the "restart" button, and you have an anaconda worksheet.
```
%auto
anaconda3 = jupyter('anaconda3')
%default_mode anaconda3
```
Each call to jupyter() launches its own Jupyter kernel. So you can have more than one instance of the same kernel type in the same worksheet session.
```
p1 = jupyter('python3')
p2 = jupyter('python3')
p1('a = 5')
p2('a = 10')
p1('print(a)')   # prints 5
p2('print(a)')   # prints 10
```

### <a name="features"/> Question: What Features are Supported?

The features listed below are demonstrated in sample worksheets at  
https://github.com/sagemath/cloud-examples/tree/master/sagews-jupyter.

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
1. Autocompletion, if supported by jupyter kernel - tested with python, R, and bash.

### <a name="get-help" /> Question: How Can I get Jupyter-related Help?

You can get a version of this help message from within a sage worksheet, regardless of default mode, with
```
%sage
jupyter?
```

### <a name="ipython-nb" /> Question: I want to use a Jupyter Notebook (with Sage support)

Click "+New", then enter a filename and click `Jupyter Notebook`.   This is Jupyter, but enhanced with realtime synchronization.  You can also just run a standard Jupyter notebook server (no sync, not integrated into cloud) by
(1) finding your project's id in project settings, then (2) visiting https://cloud.sagemath.com/YourProjectIDMustGoHere/port/jupyter (you will possibly have to refresh your browser if this takes too long the first time). Any collaborator on your project can securely use the Jupyter notebook server by visiting this link, but nobody else can.

If you want to make Jupyter Sage-friendly, so the Sage preparser and library are available, type

     %load_ext sage

Note: nobody has added support for displaying plots yet to this mode (but Volker Braun just did a lot of work on this and it is coming soon!).  As a temporary workaround, this function will display a Sage plot:

```
def showplot(g):
    import IPython.display
    save(g, 'a.png')
    display(IPython.display.Image('a.png'))
```

For example, this will now work:

```
g = plot(sin,(0,5)) + plot(cos, (0,5), color='red')
showplot(g)
```

### <a name="known_issues" /> Question: Are there any Known Issues with Jupyter in SageMathCloud?

1. Raw input hangs the worksheet: `a = raw_input("type here: ")`.
1. If `default_mode` is enabled for the jupyter magic and a cell starts with a jupyter magic command, the cell needs to start with a comment or mode decorator, or the jupyter magic will be interpreted as a sagews magic.
1. Long docstring and `magic` create scrollable div, but there is no close button.
1. If the jupyter kernel crashes, it must be restarted manually.
1. `%load somefile` - hangs the .sagews
1. Embedded youtube widget is rendered multiple times.
1. ipywidgets are not supported.
1. `jupyter?` calls \_get_doc() three times
```

### <a name="own-ipython"/> Question: I want to use my own copy of Jupyter, which is part of my own Python stack

You can install *any* version of Python you want into your own project -- just download and build it locally, and install Jupyter (and whatever you want) into it. Then, make a directory "bin" in the home directory of your project and put a symlink to your ipython there, e.g.,

    cd ~/bin/
    ln -s /path/to/your/ipython .

In project settings, restart your project server (just to be sure), then make sure that when you type "ipython" on the command line, you get *your* Jupyter. Then clicking on existing Jupyter notebooks or creating new ones (through the gui) should use *your* copy of Jupyter.  It just uses the "Jupyter" that is in the path, since ipython-notebook just sets up some options and runs "ipython notebook" (look at ~/.smc/ipython-notebook).

### <a name="cite2c" /> Question: I want to install the cite2c Jupyter extension, so I can use  Zotero

(WARNING: Due to people launching attacks from SMC, you must [pay to enable](https://cloud.sagemath.com/policies/pricing.html) network access for your project in order to use github.)

Do the following in a terminal:

    git clone https://github.com/takluyver/cite2c.git && cd cite2c && sage install.py

Now when you open a Jupyter notebook, there will be two new buttons at the end of the button bar, which will let you insert citations.

### <a name="jupyter-in-general"/> How do I use a Jupyter kernel from a Sage worksheet?

See [Sage Jupyter](sagejupyter)

### <a name="jupyterownkernel" /> Question: How can I add my own Jupyter Kernel?

Jupyter Kernels are small JSON files, telling the Jupyter Notebook what program to start to communicate with the actual kernel that holds your working session and executes your code.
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

Once that file is there, click the reload button (top right of the jupyter notebook) to let it search for kernels and find your configuration.


### <a name="fundamental-theorem"/> Question: I want to XXX, but I don't see XXX above.

Do not hesitate to email THE LINK TO YOUR PROJECT TO help@sagemath.com or <https://groups.google.com/forum/?fromgroups#!forum/sage-cloud>