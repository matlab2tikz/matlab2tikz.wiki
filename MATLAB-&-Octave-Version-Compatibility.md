We strive to keep `matlab2tikz` compatible on a wide range of modern versions of MATLAB and Octave for all major operating systems. `matlab2tikz` automatically checks the version of MATLAB/Octave and whether it is "modern" enough.

## Known incompatibilities

* `ismatrix` has a different meaning on MATLAB (R2010b) and Octave. Its use should therefore be avoided (unlike what `mlint` in MATLAB suggests).

## External Resources
* On [Dynare Wiki: MATLAB Versions Compatibility](http://www.dynare.org/DynareWiki/MatlabVersionsCompatibility), an extensive list of changes in MATLAB over the years is documented.
* In the [Differences between MATLAB & Octave section](http://en.wikibooks.org/wiki/MATLAB_Programming/Differences_between_Octave_and_MATLAB) of the [MATLAB programming wikibook](http://en.wikibooks.org/wiki/MATLAB_Programming), some (mostly syntactic) differences are covered.
* On [this website](http://lasp.colorado.edu/cism/CISM_DX/code/CISM_DX-0.50/required_packages/octave-forge/doc/compatibility.html) some MATLAB-Octave differences are documented. Especially the debugging commands can be useful. Note that the site, otherwise, seems to be quite old.
* The MathWorks also have the documentation for [old releases](http://www.mathworks.nl/help/doc-archives.html) available at their website. Unfortunately, this is only for users which have an active support contract (e.g. universities with a Total Academic Headcount license). 