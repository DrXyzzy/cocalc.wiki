# What Software runs "under the hood" at SageMathCloud?

The following software is used by SageMathCloud under the hood. It's either installed directly or slightly modified to fit into the infrastructure.

* [Sage](http://www.sagemath.org) - Sage is an open-source mathematics software system. It is the patron for SageMathCloud's name.
  * Inside Sage, there are [a lot of components](http://sagemath.org/links-components.html) bundled. Note, they maybe replace existing system-wide software like Python libraries and R. (i.e. there is a difference between `sage -R` vs. `R`, `sage -ipython` vs. `ipython` and of course, `sage -python` vs. `python`.)

* [IPython](http://www.ipython.org) - This is a shell, a notebook and a distributed computing environment built on top of Python.

* [R Statistical Software](http://r-project.org/) - the R-project provides a statistical programming language and a vast plethora of packages on top of it to extend it's core functionalities.

* [LaTeX](http://www.latex-project.org/) - SageMathCloud provides the capability to author LaTeX documents online. This is a typesetting system with a focus for high-quality layout and formulas. Besides `pdflatex`, also other variants like `XeTeX` and [LuaTeX](http://www.luatex.org/) are installed and available.

* [Linux](http://www.linux.org) - The famous open-source operating system, which holds together everything. The used variant is [Ubuntu](http://www.ubuntu.com).

* [Python](http://www.python.org) - Python is a general purpose programming language.
The following notable Python packages are installed:
 * [matplotlib](http://matplotlib.org/) - a plotting library for producing high-quality graphics for screens and publications.
 * [pandas](http://pandas.pydata.org/) - a multi-purpose data-structure for holding all kinds of data.
 * [statsmodels](http://statsmodels.sourceforge.net/) - statistics in Python
 * ... 


[![Analytics](https://ga-beacon.appspot.com/UA-34321400-3/wiki/Software.md)](https://github.com/igrigorik/ga-beacon)