This page explains the meaning of the different [labels](../labels) in the [issue tracker](../issues).

Management labels
-----------------
These labels serve to track the progress of an issue report or communicate the intent.

* **feature request**: when a new feature is requested (or an old one needs to be extended) 
* **discussion**: everybody is encouraged to join the discussion, probably some consensus needs to be reached
* **workaround-exists**: a work-around for the issue is known and has been described in the issue report. 
  - On closed issues, this can mean that the work-around is regarded as the proper way to do something.
  - On open issues, this means that the issue is slightly less urgent but will be tackled eventually.
* **work-in-progress**: under active development. For [pull requests](../pulls), this means the code *should NOT be merged yet*.

Environment-related labels
--------------------------

* **matlab** This is a MATLAB-specific issue (i.e. cannot be reproduced in Octave)
* **HG2** All issues related to Handle Graphics 2 (HG2), i.e. the default graphics framework introduced in MATLAB R2014b.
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