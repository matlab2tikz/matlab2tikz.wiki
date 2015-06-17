This page documents some common problems and pit-falls that can occur both when using `matlab2tikz` or when you are changing its source code.

* [TeX capacity exceeded](TeX-capacity-exceeded,-sorry) has its own page.
* Boxplots exported from R2014a and below may fail to compile in LaTeX with a `dimension too 
large` error. There is a specific [work-around](http://www.mathworks.com/matlabcentral/fileexchange/48462-boxplot-correction-for-tikz-export) available on the FileExchange in case `cleanfigure` doesn't cut it.
* **Images look blurry when exported to PNG**. This is a known feature of many PDF viewers (e.g. see [StackOverflow](http://tex.stackexchange.com/questions/1162/included-png-appears-blurry-in-pdf)). Some viewers (e.g. Apple Preview) allow to switch this off in the settings.
* `pgfplots 1.12` is [known](../issues/553) to have some incompatibilities with the LuaLaTeX compiler. Those bugs are [fixed](http://pgfplots.sourceforge.net) in `pgfplots 1.12.1` (included from TeX Live 2015 onwards).
* `pgfplots` and the [`signalflow`](http://www.texample.net/tikz/examples/signal-flow-building-blocks/) package are incompatible. A [work-around](http://sourceforge.net/p/pgfplots/bugs/33/) exists that you can load into your LaTeX document:
```latex
\usepackage{pgfplots}
\let\OLD=\pgfnodeparttextbox
\usepackage{signalflowdiagram}
\let\pgfnodeparttextbox=\OLD
```
* Some features in MATLAB/Octave may have changed. More information is on [another page of the wiki](MATLAB-&-Octave-Version-Compatibility).