# Unit tests

## Running the test suite

To use the test suite yourself, do the following.

1. Start MATLAB(R), go to the folder `test/`.
2. Execute `matlab2tikz_acidtest()` to run all tests, or optionally `matlab2tikz_acidtest( [3:15] )` to run only a certain number of tests. This script will produce PDF "screenshots" of your MATLAB(R) as well as TikZ-conversions of the plots. Those are all included in a LaTeX file at `test/tex/`.
3. Go to `test/tex/` and compile the LaTeX file `acid.tex`. On Unix systems, this can be done by typing `make`.
4. Review the file `acid.pdf`.

## Adding test cases

If you have discovered and fixed a bug in matlab2tikz, and you'd like to be sure that other contributers will not destroy the functionality that you added, then you may want to think about adding a test function for your case.

To this end, edit the file `test/testfunctions.m` and add a routine that produces a MATLAB(R) plot at the end of the file, e.g.,
```matlab
% =========================================================================
% *** FUNCTION ylabels
% =========================================================================
function description = ylabels()

  x = 0:.01:2*pi;
  H = plotyy(x,sin(x),x,3*cos(x));

  ylabel(H(1),'sin(x)');
  ylabel(H(2),'3cos(x)');

  xlabel(gca,'time')

  description = 'Separate y-labels.';
end
% =========================================================================
% *** END FUNCTION ylabels
% =========================================================================
```

Also, append a handle of this function to the list of handles at the beginning of the file. Now, your function is included into the test suite.