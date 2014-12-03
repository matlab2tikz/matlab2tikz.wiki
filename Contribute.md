## I've found a bug!

`matlab2tikz` is in constant motion and there are things that it can't quite handle yet. Sometimes, labels may be misplaced or `matlab2tikz` may abort with an error message and not plot anything at all. Also, maybe it can't handle the `fancyPlottingRoutine()` of yours quite yet, but you really really need high-quality figures for the deadline at midnight?

If the latest matlab2tikz release is a while ago and your see a bunch of commits since then at https://github.com/matlab2tikz/matlab2tikz/commits/, your best guess is to get the latest code from GitHub and see if it already works.

If not, it'd certainly be helpful to point out what doesn't work.
You can then best create an [issue ticket](https://github.com/matlab2tikz/matlab2tikz/issues). This way, you can be sure that all developers see your problem/suggestion and it is not going to drown in any e-mail inbox.

When pointing out an issue, it's most useful to provide a *simple* plot that demonstrates what goes wrong.

  * Don't overload the figure. If some labels are misplaced, create a figure that has a misplaced label, and leave the colormapped surf-contour 3D plot with all bells and whistles out. This makes it easier to find out what the problem is and come up with a fix.
  * Only submit the MATLAB (".m") file. The matlab2tikz command line output and the resulting LaTeX file can be reproduced with the MATLAB file already (unless you have strong indications that the bug is some intricate TikZ/pgfplots problem).

# Contribute

## Contribute code and ideas
If you have an idea of how to add functionality to matlab2tikz, or you see a bug and are motivated enough to fix it, I'll be happy to review and include your changes.

There are different ways of how to contribute your code, here are a few (starting with the easiest for me to handle).
Note that, in any case, a small test case that demonstrates the previous bad and now good behavior is always helpful.

* Fork `matlab2tikz` on GitHub, add your changes, and send a [pull request](http://help.github.com/send-pull-requests/). Please follow the [recommended workflow](Recommended-git-workflow).

* Create a patch from git directly and send it to me trough an issue ticket or by e-mail. The workflow for this approach is explained here http://ariejan.net/2009/10/26/how-to-create-and-apply-a-patch-with-git.

* Create a patch with `diff`. As opposed to the previous two methods that your name will not appear in the git log.

* If the change is trivial, send me a snippet through an issue ticket and let us know where it should be included.

## Running the test suite

To use the test suite yourself, do the following.

1. Start MATLAB(R), go to the folder `test/`.
2. Execute `testMatlab2tikz()` to run all tests, or optionally `testMatlab2tikz( [3:15] )` to run only a certain number of tests. This script will produce PDF "screenshots" of your MATLAB(R) as well as TikZ-conversions of the plots. Those are all included in a LaTeX file at `test/tex/`.
3. Go to `test/tex/` and compile the LaTeX file `acid.tex`. On Unix systems, this can be done by typing `make`.
4. Review the file `acid.pdf`.

## Adding test cases

If you have discovered and fixed a bug in matlab2tikz, and you'd like to be sure that other contributers will not destroy the functionality that you added, then you may want to think about adding a test function for your case.

To this end, edit the file `test/testfunctions.m` and add a routine at the end that produces a MATLAB(R) plot at the end of the file, e.g.,
```matlab
function description = ylabels()

  x = 0:.01:2*pi;
  H = plotyy(x,sin(x),x,3*cos(x));

  ylabel(H(1),'sin(x)');
  ylabel(H(2),'3cos(x)');

  xlabel(gca,'time')

  description = 'Separate y-labels.';
end
```

Also, append a handle of this function to the list of handles at the beginning of the file. Now, your function is included into the test suite.