# Usage on CUBIC Cluster

Cluster uses Singularity, not Docker
AND a wrapper exists which facilitates use

Wrapper of GLISTR 3.1.0 currently exists in: ```/cbica/home/minockj/glistr-3.1.0/bin/```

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

Instructions for use with wrapper:
Execute command with all arguments: ```/path/to/wrapper/[EXECUTABLE] [FLAGS/ARGUMENTS needed by executable]```
  - For example: ```/cbica/home/minockj/glistr-3.1.0/bin/GLISTR -h```

This command can be included into an sge script
  - ```qsub-run -c [COMMAND] > run_exec.sge```
  - ```qsub run_exec.sge```

Notes:
 - ```glistr``` and ```GLISTR``` are both acceptable for the GLISTR executable
 - All executables except for GLISTR use glistr-3.0.0
 - The executable names are symbolic links, the actual wrapper script is called "wrapper".  PLEASE DO NOT move the wrapper script, links, or image files unless you are an admin
 - If any symbolic links are broken, please unlink: ```unlink [executable]``` and relink: ```ln -s wrapper [executable]```
 - The wrapper has a hard-coded path to the images, if anything within the directory ```glistr-3.1.0/``` is moved, please update "wrapper" and any links accordingly