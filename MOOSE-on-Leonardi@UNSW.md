Leonardi is a HPC cluster from the Faculty of Engineering at UNSW.  This page documents how to compile and run Moose on it. Here's a short table of contents:

* [How to use Leonardi](#user-content-how-to-use-leonardi)
* [Compiling/Updating Moose](#user-content-compiling-moose)
* [Running Moose/Redback](#user-content-running-moose-or-redback)


# How to use Leonardi
This will get you started: http://leonardi.unsw.wikispaces.net/Getting+Started

We also have a tutorial introducing you to Linux and HPC in general: http://cfdlab.unsw.wikispaces.net/file/detail/hpc-tutorial-gsoe9400.pptx

Connect to the cluster for example (using your proper zID) with
    
    ssh <username>; e.g. z123456>@leonardi.eng.unsw.edu.au
    
To run MOOSE/Redback jobs on Leonardi, more fancy scripting tips can be found:
* [regarding PBS](https://wiki.hpcc.msu.edu/display/hpccdocs/Advanced+Scripting+Using+PBS+Environment+Variables) (external link)
* [regarding mpirun](https://www.open-mpi.org/doc/v1.8/man1/mpirun.1.php) (external link)

To submit a job:
    
    qsub <jobscript_filename>

Please note that you have to specify which queue your job belongs to in your jobscript or you'll get an error.
    
To track status of jobs:
    
    squeue -u <username; usually zID>

You will see lines like this:
    
    26062   short64  CASE1-7 z3268988  R    5:08:11      1 ec06b01
    
the first number is the job number.  'R' means it's running.  'C' would means it's cancelled (or finished).

To see when your job will be started:
    
    squeue --start -j <jobnumber>
    
To delete a job:
    
    qdel <job id; get this from qsub/qstat>

To watch a job's output in real-time:
    
    tail -f <filename of output; usually slurm-(jobnumber).out>
    
For job optimization, the following may be useful (to be expanded on):
    
    Slurm srun
    Sacct
    Scontrol show job
    
# How to transfer files To/From Leonardi
We use FileZilla (be careful of the bundled adware!  Don't use the Sourceforge installer).

Do NOT use FireFTP.  It causes file corruption.

# Compiling Moose

The following instructions allow you to install (download and compile) all required components to run redback on Leonardi:
* copy the following files from [doc/installation/Leonardi](https://github.com/pou036/redback/blob/master/doc/installation/Leonardi) to your home directory on Leonardi:
 *  `install.sh`
 *  `moose-dev-gcc`
 *  `test_redback.pbs`
* Edit `install.sh`. Change the value (0 or 1) of the three following flags at the top of the file, depending on what you want to do. The defaults (all three values set to 1) installs everything.
 * `DO_INSTALL_PREREQUISITES=0` to (not) install petsc 
 * `DO_COMPILE_LIBMESH=0` to (not) install libmesh
 * `DO_INSTALL_OR_UPDATE_MOOSE_REDBACK=0` to (not) install/update Moose and Redback
* `chmod u+x install.sh` to make that file executable.
* `./install.sh` to run the script. This should take about 45min. Note that this script *is* meant to be executed on the head nodes as the blades don't have CMake installed.
* Test your installation by running a short redback benchmark: `qsub test_redback.pbs`
* Clean up. You can now delete the `tmp` directory, as well as the files `~/moose-dev-gcc`, `~/test_redback.pbs` and `install.sh`.

## Known problems
- You might experience a pause in the script with the following prompt:
    
    ATTENTION! pax archive volume change required.
    Ready for archive volume: 1
    Input archive name or "." to quit pax.
    Archive name >
    
If this is the case, just type a dot (".") and press enter to continue. This problem arises from changes in libmesh and automake, which are independent projects from moose, so this prompt might or might (re-)appear in the future...

- If you have a Redback or Moose directory that _doesn't_ contain the respective code, the script will fail.

## Producing a stable version for others to use
The script `install.sh` can be touched (to your own risks!) to produce a "stable" version (for example in `/home/z3506778`) of Moose and Redback that will be used by other users. To do so:
* edit `install.sh` to change the INSTALL_ROOT_DIR variable to `~/stable_MOOSE` for example.
* run the script as described above to install everything needed

# Running Moose or Redback

## Running the precompiled version
There are recommended "stable" versions of Moose and Redback (in Thomas' directory) to use for anyone who doesn't need to compile their own. See an example job script [doc/installation/Leonardi/test-stable-redback.pbs](https://github.com/pou036/redback/blob/master/doc/installation/Leonardi/test-stable-redback.pbs). Basically it boils down to 
    
    module load rocks-openmpi
    module load opt-python
    export STABLE_MOOSE_ROOT_DIR=/home/z3506778
    cd <working_dir>
    mpirun -n <nb_procs> $STABLE_MOOSE_ROOT_DIR/projects/redback/redback-opt -i <input_file.i>
    

## Running your own compiled version
Once you have a clean version installed in your own directory (instructions above), you can submit simulations as jobs to the queue by following the example described in the job file [doc/installation/Leonardi/test-own-redback.pbs](https://github.com/pou036/redback/blob/master/doc/installation/Leonardi/test-own-redback.pbs)

Basically it boils down to 
    
    module load rocks-openmpi
    module load opt-python
    cd <working_dir>
    mpirun -n <nb_procs> <path_to_redback-opt> -i <input_file.i>
    