get .Renviron from me to get all the file paths, and edit as necessary

### pseg
The database compilation and query code as it is now. Open `3-query.R` and edit the species name, and run the script. It will write the output files to whatever directory is stored in "out"

### blkdrum
`StandardizeIndexGLM2_PSEGBlackDrum-jess.R` is my code for the black drum index, that runs off my data pulls from PSEG. To update, need to pull seine catch and length from PSEG. "out" is the directory where the output file will be written

### NJOTindex_stratified
Lindy's SAS index code converted to R. Edit `spp_run.R` to specify species, area, cruise, and "outdir" where the output files will be generated

### mrip_inhouse
`inhouse_outlier_id.R` is my script for our in-house process of generating outputs to identify MRIP outliers. Need to update the wave and prelim year for a given run. The .Renviron var "OUT" is the path where the files will be written out

my other repos of projects that need to be managed separately:  
[tog update](https://github.com/dendroica/tog)  
[MRIP R package](https://github.com/dendroica/mriptools)  
