
Deprecated.   It doesn't work anymore this way because axi-tools allows you to create netcdf files with AHI data that SIFT recognizes.  The extra step to make geotiffs is not necessary.

How to create datasets for SIFT.

I do this on iris with scripts that Dave Hoese put together, and it worked nicely in September/October 2016

(1)	You have to find the data from Himawari – the data aren’t available forever.  You can request data older than 3 months, but isn’t it easier to grab it when it’s there.  The data sits here:  /fjord/awg/ait/dc/jma/himawari08/ahi/  -- and then there are plenty of subdirectories, one for each image time, so every 10 minutes.  For example, the 0700 UTC imagery from Oct 12th is:  /fjord/awg/ait/dc/jma/himawari08/ahi/2016/2016_10_12_286/0700

(2)	There’s a script available:  hsd2nc2km_iris.bash .  This is in my directory on iris, i.e., /home/scottl/hsd2nc2km_iris.bash – the data gathering is invoked in this way:
a.	for t in 0000 0100 0200 0300 0400 0500 0600 0700; do sbatch hsd2nc2km_iris.bash "/fjord/awg/ait/dc/jma/himawari08/ahi/2016/2016_09_12_256/${t}/HS_H08_20160912_${t}_B@@_FLDK_R@@_S@@@@.DAT"; done
b.	This will get data at 0000, 0100, 0200, … , 0700 on 12 September 2016.  You could specify an individual band if you want:  B@@ would become B08, for example, for band 8.
c.	Before this runs, you need to specify, in the bash file, the out directory.  These should be on a file system with room – the data created can consume a lot of space.  And there are paths to python, etc., that work now, but these may change with time.

(3)	Another script transforms the netCDF files created above (with hsd2nc2km_iris.bash) .  There’s an input directory – that should be the same as the output directory in the .bash file in (2).   An output file needs to be specified.   Another set of input required is the name of the files that are in that input directory, and that file can be generated this way:   ls -1 /odyssey/scratch/scottl/outdir/ > ~/sift_netcdfs_1.txt ;  /odyssey/scratch/scottl/outdir/ was the clean output directory into which the hsd2nc2km_iris file wrote.    You need to know how many files there are (piping the listing into the unix command wc can do that).

(4)	sbatch --array=1-128 sift2_geotiff_creation.sbatch /home/scottl/sift_netcdfs_1.txt  .  There are 128 file names in the sift_netcdfs_1.txt file.



You can control the domain that is output if you edit to the sift2_geotiff_creation.sbatch file.  The line you have to change is this one:

python -m sift.project.ahi2merc -vvv --tiled --compress DEFLATE **--extent 120 -5 150 35** --predictor 1 --blockxsize 256 --blockysize 256 --input-pattern "${FILE}" "${IDIR}" ${ODIR} || oops "Python failed: $SLURM_ARRAY_TASK_ID : $FILE"

As it's written above, the --extent keyword is limiting the region of output, in this case from 5 degrees south to 35 degrees north, and from 120 E to 150 E.  If you want a full disk image, just get rid of --extent and its 4 entries entirely


One more thing:  after a while, data are shifted off the archive on /fjord
If you need old data, you can find it here:  /arcdata/nongoes/japan/himawari08/ -- within the subdirectories beneath

Oh, and one more more thing -- sometimes the creation of the .merc.tif files will not complete (this is the sift2_geotiff_creation.sbatch).  When that has happened, I rerun for the missing files and things generally work.   The iris cluster might be stepping on the job to let others run.


Coda:  I tried re-creating data with sift2_geotiff_creation.sbatch 1 week later, and problems ensued.  Investigation by Dave Hoese revealed that his conda environment (where python and all other third-party packages were installed, activated within the sbatch) was on /odyssey/scratch, where it has a 7-day lifespan/tmpwatch.  Libraries and executables were deleted and problems ensued.  It's now installed it in Dave's home directory so it shouldn't get deleted.