## I've found a bug!/I want candy!

matlab2tikz is in constant motion and there are things that it can't quite handle yet. Sometimes, labels may be misplaced or matlab2tikz may abort with an error message and not plot anything at all. Also, maybe it can't handle the `fancyPlottingRoutine()` of yours quite yet, but you really really need high-quality figures for the deadline at midnight?

If the latest matlab2tikz release is a while ago and your see a bunch of commits since then at https://github.com/nschloe/matlab2tikz/commits/, your best guess is to get the latest code from GitHub and see if it already works.

If not, it'd certainly be helpful to point out what doesn't work.
You can then best create an issue ticket at https://github.com/nschloe/matlab2tikz/issues. This way, you can be sure that all developers see your problem/suggestion and it is not going to drown in any e-mail inbox.

When pointing out an issue, it's most useful to provide a *simple* plot that demonstrates what goes wrong.

  * Don't overload the figure. If some labels are misplaced, create a figure that has a misplaced label, and leave the colormapped surf-contour Simulink 3D plot out. This makes it easier to find out what the problem is and come up with a fix.
  * Only submit the MATLAB file. The matlab2tikz command line output and the resulting LaTeX file can be reproduced with the MATLAB file already.

## Contribute code
If you have an idea of how to add functionality to matlab2tikz, or you see a bug and are motivated enough to fix it, I'll be happy to review and include your changes.

There are different ways of how to contribute your code, here are a few (starting with the easiest for me to handle).
Note that, in any case, a small test case that demonstrates the previous bad and now good behavior is always helpful.

1. Fork matlab2tikz on GitHub, add your changes, and send a pull request. More information can be found at http://help.github.com/send-pull-requests/.

2. Create a patch from git directly and send it to me trough an issue ticket or by e-mail. The workflow for this approach is explained here http://ariejan.net/2009/10/26/how-to-create-and-apply-a-patch-with-git.

3. Create a patch with `diff`. As opposed to the previous two methods that your name will not appear in the git log.

4. If the change is trivial, send me a snippet through an issue ticket or by e-mail and let me know where it should be included.