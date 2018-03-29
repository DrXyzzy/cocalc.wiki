# Jupyter Notebook: Classical Versus CoCalc

If you are having trouble with the [CoCalc Jupyter Notebook](http://blog.sagemath.com/jupyter/2017/05/05/jupyter-rewrite-for-smc.html), you can switch to the Classical Jupyter Notebook.   You can always switch back to CoCalc Jupyter easily later (and please let us know what is missing so we can add it!).  

To switch:

 - Click the button "CoCalc Jupyter Notebook" from within an existing classical Jupyter notebook, or
 - Select File -> "Switch to Classical Notebook" from within a CoCalc Jupyter notebook, or
 - Click the checkbox labeled "Jupyter classic" in your [Editor settings](https://cocalc.com/settings?session=).

As of October 2017, the main reasons to use the classical notebook are:
  - interactive widget support
  - reading interactive input at least 3 times
  - need certain extensions.

See our [list of Jupyter related issues](https://github.com/sagemathinc/cocalc/issues?q=is%3Aissue+is%3Aopen+label%3AA-jupyter) for more details.

## Big WARNING

Multiple people simultaneously editing a notebook, with some using classical and some using the new mode, will NOT work!  Switching back and forth **will** cause problems (you may need to use TimeTravel to recover).  *Please avoid using classical notebook mode if you possibly can!*

## Alternatives

You can also just easily run the full classical Jupyter notebook server from a project.  In your project's settings, click the link labeled "Plain Jupyter Server".

<img src="https://user-images.githubusercontent.com/528072/35364630-cde5ded4-0135-11e8-8bdb-aba6675325f4.png" width="60%">

Using this option has an advantage: it does not affect your `Jupyter classic` Editor setting, allowing you to keep CoCalc Jupyter notebook as the default for opening .ipynb files in the CoCalc main interface.