# I would like to use VPython in CoCalc

VPython introduces specific HTML elements, which are only currently designed to only work with the classical Jupyter notebook. On CoCalc, we use our own implementation of Jupyter, which leverages features of CoCalc (realtime sync, history, etc.), but utilities like VPython are not aware of this and CoCalc isn't compatible with them.

To use VPython, you must use [the classical Jupyter notebook](https://github.com/sagemathinc/cocalc/wiki/JupyterClassicModern), which you can also use in CoCalc.
