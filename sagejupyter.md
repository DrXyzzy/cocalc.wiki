# Sage Worksheets as Jupyter Clients

## Starting a Jupyter kernel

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
Get a version of this help message from within a sage worksheet, regardless of default mode, with
```
%sage
jupyter?
```

## Supported Features

Features listed below are demonstrated in sample worksheets at  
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

## Known Issues

1. Raw input hangs the worksheet: `a = raw_input("type here: ")`.
1. If `default_mode` is enabled for a jupyter mode and you would like a cell to start with a jupyter magic command, the first line of the cell should be a comment or mode decorator, or the jupyter magic will be interpreted as a sagews mode.
1. Long docstring and `magic` create scrollable div, but there is no close button.
1. If the jupyter kernel crashes, it must be restarted manually.
1. `%load somefile` - hangs the .sagews
1. Embedded youtube widget is rendered multiple times.
1. ipywidgets are not supported.
1. `jupyter?` calls \_get_doc() three times
```
