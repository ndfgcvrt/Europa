# On Estimating Global Distribution of Europa's Ice Shell Thickness

This repository provides the model input parameters for eight Europa ice shell simulations. Each plain-text file, from `input_case1` through `input_case8`, corresponds to the numbered case in its filename.

## Comparing cases

Open any two input files in a text editor or run `git diff --no-index input_case1 input_case2` to compare their settings. Lines beginning with `#` are comments.

## Running a case

All eight configurations reference `./refstates/Refstate37ES`. Provide the reference-state file at that path relative to the working directory, or update `refstate_file`. Check the output directory before running each case. The model executable, reference-state file and simulation outputs are not included.
