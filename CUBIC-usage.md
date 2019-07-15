# Usage on CUBIC Cluster

Cluster uses Singularity, not Docker
AND a wrapper exists which facilitates use

GLISTR also exists as a module on the cluster

Wrapper of GLISTR 3.1.0 currently exists in: ```/cbica/software/lab/glistr/3.1.0/bin/```

All executables include:
 - ConcatenateFields
 - EvaluateQ
 - GLISTR
 - NormalizeImage
 - ResampleDeformationField
 - ResampleImage
 - ReverseDeformationField
 - WarpImage
 - WarpImageNN

To use as module for GLISTR: ```module load glistr/3.1.0```
To use as module for other executables: ```module load glistr/3.0.0```
Using ```cd $GLISTR_DIR``` brings the user to directory of loaded glistr module (shortcut to path)

Instructions for use with wrapper:
Execute command with all arguments: ```/path/to/wrapper/[EXECUTABLE] [FLAGS/ARGUMENTS needed by executable]```
  - For example: ```/cbica/software/lab/glistr/3.1.0/bin/GLISTR -h```

This command can be included into an sge script
  - ```qsub-run -c [COMMAND] > run_exec.sge```
  - ```qsub run_exec.sge```

Notes:
 - ```glistr``` and ```GLISTR``` are both acceptable for the GLISTR executable
 - All executables except for GLISTR use glistr-3.0.0
 - The executable names are symbolic links, the actual wrapper script is called "wrapper".  PLEASE DO NOT move the wrapper script, links, or image files unless you are an admin