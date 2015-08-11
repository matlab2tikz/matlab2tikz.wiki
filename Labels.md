This page explains the meaning of the different [labels](../labels) in the [issue tracker](../issues).

# Management labels

These labels serve to track the progress of an issue report or communicate the intent.

* **feature request**: when a new feature is requested (or an old one needs to be extended) 
* **discussion**: everybody is encouraged to join the discussion, probably some consensus needs to be reached
* **workaround-exists**: a work-around for the issue is known and has been described in the issue report. 
  - On closed issues, this can mean that the work-around is regarded as the proper way to do something (or has been fixed since).
  - On open issues, this means that the issue is slightly less urgent but will be tackled eventually.
* **work-in-progress**: under active development. 
* **do-not-merge**: means the pull request *should NOT be merged yet*.

## Version labels

These labels indicate how big a change is on the API level (the calling syntax of our different public functions).
They should be assigned following the specs of [Semantic Versioning 2.0](http://semver.org/spec/v2.0.0.html):

* **+1.0.0** (i.e. "major" change): when you make incompatible API changes,
* **+0.1.0** (i.e. "minor" change): when you add functionality in a backwards-compatible manner, and
* **+0.0.1** (i.e. a "patch"): when you make backwards-compatible small improvements (e.g. refactorings) or bug fixes.

This does not actually assign the new version number, but indicates to the other developers how the version number should be increased when those issues are incorporated into the releases in `master`.
Note also that these do *not* imply importance of the issue nor an estimate of the workload!

Environment-related labels
--------------------------

* **matlab** This is a MATLAB-specific issue (i.e. cannot be reproduced in Octave)
* **HG1** All issues related to Handle Graphics 1 (HG1), i.e. the default graphics framework in MATLAB 2014a and older.
* **HG2** All issues related to Handle Graphics 2 (HG2), i.e. the default graphics framework introduced in MATLAB R2014b.
* **HGx-Rxxxx** Issues related to a specific version (xxxx) of MATLAB, that cannot be reproduced in other versions.
* **octave** This is an Octave-specific issue (i.e. cannot be reproduced in MATLAB)
* **deprecated** This bug is related to a deprecated environment of MATLAB, Octave, TikZ, pgfplots, ... Such issues have very low priority or will not be fixed at all.
* **dependency-related** This issue is tightly coupled our dependencies (e.g. LaTeX, pgfplots, TikZ, MATLAB, Octave, ...) and their specific behavior, bugs or missing features. The best (or only) place where such issues can be fixed, is in the dependency instead of in `matlab2tikz`.

You should not apply both **octave** and **matlab** labels to a single issue.

Feature-related labels
----------------------
Many of these labels indicate that something is not "default" or specific to a certain environment.

* **3D Plots** The bug is related to a 3D plotting function (instead of 2D plots)
* **Cleanfigure** Issue is related to the `cleanfigure` function and/or its point-reduction algorithm
* **subplots** Issues related to multiple plots per figure or plot placement
* **Text** Issues related to text handling (e.g. conversion of included LaTeX text boxes, labels, ...)
* **development** Issues related to developer-only interfaces (e.g. testing, Travis, code organization, ...)