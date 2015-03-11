## I've found a bug!

`matlab2tikz` is in constant motion and there are things that it can't quite handle yet. Sometimes, labels may be misplaced or `matlab2tikz` may abort with an error message and not plot anything at all. Also, maybe it can't handle the `fancyPlottingRoutine()` of yours quite yet, but you really really need high-quality figures for the deadline at midnight?

If the latest matlab2tikz release is a while ago and your see a bunch of [new commits in our development branch](../compare/develop) that have not been incorporated into the master branch (i.e. the releases on FileExchange), your best guess is to get the latest code from our [develop branch](../tree/develop) on GitHub and see if it already works there.

If not, it'd certainly be helpful to point out what doesn't work.
You can then best create an [issue ticket](https://github.com/matlab2tikz/matlab2tikz/issues). This way, you can be sure that all developers see your problem/suggestion and it is not going to drown in any e-mail inbox.

When pointing out an issue, it's most useful to provide a *simple* plot that demonstrates what goes wrong.

  * Don't overload the figure. If some labels are misplaced, create a figure that has a misplaced label, and leave the colormapped surf-contour 3D plot with all bells and whistles out. This makes it easier to find out what the problem is and come up with a fix.
  * Only submit the MATLAB (".m") file. The matlab2tikz command line output and the resulting LaTeX file can be reproduced with the MATLAB file already (unless you have strong indications that the bug is some intricate TikZ/pgfplots problem).
  * Please clearly indicate which version of MATLAB/Octave and `matlab2tikz` you are using. If you are using `git` to manage `matlab2tikz`, please indicate the commit hash (or the output of `git describe` in the `matlab2tikz` directory).

# Contribute

## Contribute code and ideas
If you have an idea of how to add functionality to matlab2tikz, or you see a bug and are motivated enough to fix it, we are happy to review and include your changes.

There are different ways of how to contribute your code, here are a few (starting with the recommended approach).
Note that, in any case, a small test case that demonstrates the previous bad and now good behavior is always helpful.

* Fork `matlab2tikz` on GitHub, add your changes, and send a [pull request](http://help.github.com/send-pull-requests/). Please follow the [recommended workflow](Recommended-git-workflow).

* Create a patch from git directly and send it using an issue ticket or by e-mail. The workflow for this approach is explained [here](http://ariejan.net/2009/10/26/how-to-create-and-apply-a-patch-with-git).

* Create a patch with `diff`. As opposed to the previous two methods that your name will not appear in the git log.

* If the change is trivial, send us a snippet through an issue ticket and let us know where it should be included.

## Running the test suite

To use the test suite yourself, follow the instructions in our [testing README](../tree/develop/test).

## Adding test cases

If you have discovered and fixed a bug in `matlab2tikz`, and you'd like to be sure that other contributers will not destroy the functionality that you added, then you may want to think about adding a test function for your case.

To this end, edit the file `test/suites/ACID.m` and add a routine at the end that produces a MATLAB(R) plot at the end of the file (please take a look at some of the other tests to see how such a function should behave). Note that you must not call the `figure` function from within your test function.

Also, append a handle of this function to the list of handles at the beginning of the file. Now, your function is included into the test suite.

If you have access to multiple versions of MATLAB and Octave, it is also advised to test your code in MATLAB 2014a (or slightly older), MATLAB 2014b or newer and the latest Octave version.