### Input files, working directory
##### `<input file>`
Set input file including path and file name. The file is a Python file 	with the fossil occurrence data (as list of Numpy arrays) and, optionally, one or more continuous traits. Input files with correct formatting can be generated using the R script `pyrate_utilities.R` (see above).
Example:
`python PyRate.py path_to_input_file/Ursidae_PyRate.py`

#####`-wd`
Define working directory where all output files will be saved. If not specified, output files will be saved in the same directory as the input file.
Example:
`-wd path_to_target_directory`

#####`-j`
If the input file includes several data sets, e.g. generated using the R script `pyrate_utilities.R` to account for uncertainties of fossil ages, this command defines which data set will be analyzed.
Example:
`-j 1`  (default; the first data set from the input file is analyzed)

##### `-out`
Add tag to default stem name of output files. This command is useful to avoid overwriting output files when running several instances of the same analysis.
Example:
`-out run_2`  (adds ‘run_2’ to the name of all output files)

