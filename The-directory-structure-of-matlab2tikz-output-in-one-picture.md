# Directory structure
![](https://cloud.githubusercontent.com/assets/177360/3489924/6b520544-054f-11e4-867d-179ece91908f.png)

# Explanation
Matlab2tikz allows to indicate where certain files need to be saved.
The following options are available:
 - `filename`: sets the filename of the TikZ figure file (either as an absolute path, or a path relative to your `pwd` in MATLAB)
 - `dataPath`: sets the path to data files/figures (either as an absolute path, or a path relative to your `pwd` in MATLAB)
 - `relativeDataPath`: sets the path to data files as a path **relative** to your main LaTeX file. Technically you can also use LaTeX macros (for advanced users) or even absolute paths (which is strongly discouraged).

# Example
In this example (as illustrated with the picture above), a Unix system is assumed (e.g. Linux or Mac OS X). If you are using Windows, just imagine `C:` in front of all the absolute paths (i.e. ones that start with `/`) if that makes you feel more at ease.

In MATLAB/Octave you are running `script.m` from within a folder `/matlab`
```matlab
% contents of script.m
% TODO: your plot commands here
filename         = '/latex/figures/figure.tikz';
dataPath         = '/latex/data';
relativeDataPath = 'data';
matlab2tikz(filename, 'relativeDataPath', relativeDataPath, 'dataPath', dataPath);
```

You main LaTeX document is stored in `/latex/main.tex` and looks something like
```latex
% contents of main.tex
\documentclass{standalone}
\usepackage{pgfplots}
\usepackage{amsmath}
\begin{document}
  \input{figures/figure.tikz}
\end{document}
```

The output that `matlab2tikz` produces is a TikZ file `/latex/figures/figure.tikz` that contains e.g.
```latex
% contents of figure.tikz
\begin{tikzpicture}
\begin{axis}
  \addplot table{data/figure1.tsv};
  \addplot graphics{data/figure1.png};
\end{axis}
\end{tikzpicture}
```

together with a table file at `/latex/data/figure1.tsv' and an image file in `/latex/data/figure1.png`.
Notice that `relativeDataPath` gets passed to LaTeX without any changes (except sometimes an added `/` at the end).