Sometimes when converting a MATLAB figure into TikZ, LaTeX will bail out will bail out with an error message of the type

    ! TeX capacity exceeded, sorry [main memory size=5000000].

The error is caused by a memory limitation built into the classical TeX implementations and occurs when you try to compile documents with too many data points in it.

There are at least two possible work-arounds for this problem:

* Use LuaTeX.
  The [LuaTeX project](http://www.luatex.org/) was created several years ago in order to deal with the shortcomings of the classical TeX implementations. One of LuaTeX's benefits is that it removes the strict memory limitation. If you are using a reasonably modern TeX distribution, it is probably already included in your environment. Try

    $ lualatex main.tex

  and see if it works for you.

* Use `cleanfigure()`.
  Most of the time, you do not need as many data points as MATLAB includes in its figure. To make the figure a little sparser (without losing too much information), matlab2tikz provides the `cleanfigure()` script. In particular, the subfunction `coarsenLine()` might help you out.