We strive to keep `matlab2tikz` compatible on a wide range of modern versions of MATLAB and Octave for all major operating systems. `matlab2tikz` automatically checks the version of MATLAB/Octave and whether it is "modern" enough.

## Known incompatibilities

* `ismatrix` has a different meaning on MATLAB (R2010b) and Octave. Its use should therefore be avoided (unlike what `mlint` in MATLAB suggests).

## External Resources
On [Dynare Wiki: MATLAB Versions Compatibility](http://www.dynare.org/DynareWiki/MatlabVersionsCompatibility), an extensive list of changes in MATLAB over the years is documented.