In this page, some frequently asked questions are handled. Please feel free to add content to this page when you run into problems that other people may face as well.

Please also have a look at our [Common Problems](https://github.com/matlab2tikz/matlab2tikz/wiki/Common-problems) page.

### My plots' markers (dots) size is too big

If you have data plots of a lot of crowded dots, you may find the size of the dots matlab2tikz uses too big, as in [here](https://user-images.githubusercontent.com/10998835/90427507-25ba7a80-e0b2-11ea-92eb-7120a4e2e8ef.png). In order to that to look like [this](https://user-images.githubusercontent.com/10998835/90427631-526e9200-e0b2-11ea-8fb1-1c0ae6a48336.png), Use e.g:

```m
h = plot(1:10,'b-o')
m2tcustom(h, 'extraOptions', 'mark size=0.4pt')
matlab2tikz(...)
```

`m2tcustom` can be further used to add special tikz options. You can read more about it in the source code [here](https://github.com/matlab2tikz/matlab2tikz/blob/master/src/m2tcustom.m). This FAQ was added after [#1084](https://github.com/matlab2tikz/matlab2tikz/pull/1084).

### How can I change the number formatting?
The numbers are formatted using the features provided by pgf/TikZ (as implemented by Christian Feuersänger, the author of pgfplots).
In [chapter 92 "Number Printing" of the  pgf/TikZ manual][pgfmanual], the relevant keys are explained in detail.

E.g. if you prefer numbers formatted as "1 234.56", you can just add
```latex
\pgfset{number format/1000 sep={\,}}
```
to your LaTeX document.

### LaTeX complains "I do not know the key '...'"
If you are passing custom TikZ code to matlab2tikz, please make sure that code is valid.
Otherwise, your pgfplots version is likely outdated.
It is recommended that you update your LaTeX installation, e.g. with [TeXLive manager (tlmgr)][tlmgr] or download the latest version of your LaTeX distribution (e.g. [MikTeX][miktex], [MacTeX][mactex] or [TeXLive][texlive]).

**TODO: explain using TEXINPUTS with TDS package**

### How do I check which version of pgfplots, TikZ, ... I have?
If you compile the following document with LaTeX, the PDF output will show what versions you are using.
```latex
\documentclass{standalone}
\usepackage{tikz,pgfplots}
\begin{document}
TikZ: \expandafter\csname ver@tikz.sty\endcsname \\
pgfplots: \expandafter\csname ver@pgfplots.sty\endcsname \\
\end{document}
```

### How can I export each subplot to a different TikZ file?
You can use [subplot2plot](http://www.mathworks.com/matlabcentral/fileexchange/31136-subplot2plot) to place all your subplots in different figure windows which you can export as normal using `matlab2tikz`

```matlab
% Depends on: http://www.mathworks.com/matlabcentral/fileexchange/31136-subplot2plot
figs = subplot2plot(gcf);
for iFigure = 1:numel(figs)
    matlab2tikz(sprintf('file%d.tikz', iFigure), 'figurehandle', figs{iFigure}, ...);
end
```

### Time-series plot raises "Dimension too large" .tex error

If you export an intraday time-series plot to TikZ, you cannot compile the figure and you get latex error

    Dimension too large. \end{axis}
    
This problem arises if you used Matlab **intraday dates** like 736470.73 in your plots. The following example reproduces the issue

```matlab
dt = linspace(now(),now()+0.1,100);
y  = cumsum(randn(1,100));
plot(dt,y)
datetick
```

A workaround is to map the dates into integers and use manual xticks

```matlab
% Re-map dates and re-plot
[~,~,x] = unique(dt);
plot(x,y)

% Choose number of ticks and format of labels
numticks = 7;
fmt      = 'hh:MM';

% Set manually
ticks  = linspace(dt(1),dt(end),numticks);
labels = datestr(linspace(min(dt),max(dt),numticks), fmt);
set(gca, 'xtick',ticks, 'XTickLabel',labels)
```

If you have multiple **time series of different lengths**, first create a union of all the timestamps, then map each series into that vector

```matlab
% Sample data with two time-series
dta = linspace(now(),now()+0.1,100);
dtb = linspace(now()+0.07,now()+0.09,10);
a   = cumsum(randn(100,1));
b   = cumsum(randn(10,1));

% Map to unique time-vector
dt       = union(dta,dtb);
[~,posa] = ismember(dta,dt);
[~,posb] = ismember(dtb,dt);

plot(posa',a, posb',b)
```
After the plot, set ticks and labels as in the previous example.

[pgfmanual]: https://www.ctan.org/pkg/pgf
[tlmgr]: https://www.tug.org/texlive/tlmgr.html
[mactex]: http://tug.org/mactex/
[miktex]: http://miktex.org
[texlive]: https://www.tug.org/texlive/