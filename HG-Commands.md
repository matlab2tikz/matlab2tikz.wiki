# HG Commands
This page discusses some MATLAB commands to work with the internal structure of a figure (or other graphical objects).
In general these commands work pretty much the same for the different versions of Handle Graphics (HG):

 * HG1: primary objects until MATLAB 2014a (and I presume Octave)
 * HG2: object model starting from MATLAB 2014b.

The general difference is that in HG1, the handles are numeric, where in HG2 you get immediate access to the object. Some things that are supported in HG2 (e.g. object syntax `obj.Children`) is not supported in HG1 and so should not occur in the `matlab2tikz` code.

## Some useful commands
At the moment, we only have a list of useful commands. Eventually, these should be expanded into a more in-depth description of the following:
* [ ] `set` and `get` (also in combination with `struct` and different numbers of arguments)
* [ ] `inspect`
* [ ] `findobj` and `findall`
* [ ] `gca`, `gcf` (and their use within `matlab2tikz` by means of `m2t.currentHandles._`)
* [ ] `groot`
* [ ] `drawnow`


## Third-party tools
Some third-party tools exist to make your life easier when navigating a figure. 
* [UIinspect](http://www.mathworks.com/matlabcentral/fileexchange/17935-uiinspect-display-methods--properties---callbacks-of-an-object) is like `inspect` on steroids.

