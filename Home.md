# Welcome to the GLISTR wiki!

Segmentation Algorithm. DEPRECATED

Can be accessed through [Docker Hub](https://cloud.docker.com/u/cbica/repository/docker/cbica/glistr)

GLISTR only exists as a Docker image, Docker or Singularity must be installed in order to run.

Recommended tag to use: v3_1_0_fslv4_1_5

Instructions for use with Docker:
1. ```docker pull cbica/glistr:v3_1_0_fslv4_1_5```
2. Create folder containing all input files and output folder
3. ```docker -v /path/to/folder:/mount cbica/glistr:v3_1_0_fslv4_1_5 [FLAGS/OPTIONS for GLISTR]```
4. Use ```docker cbica/glistr:v3_1_0_fslv4_1_5 -h``` for list of flags and usage
5. Precede all file/directory arguments with ```/mount/``` except for ```--atlas_folder```
6. For ```--atlas_folder``` flag, use argument ```/GLISTR-3.1.0/data/atlas_jakob_with_cere_type```

To use with Singularity or to use on CUBIC Cluster, see [CUBIC usage] (https://github.com/CBICA/GLISTR/wiki/CUBIC-usage)
