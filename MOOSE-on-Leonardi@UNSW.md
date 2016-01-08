Leonardi is a HPC cluster from the Faculty of Engineering at UNSW.  This page documents how to compile and run Moose on it. Here's a short table of contents:

* [How to use Leonardi](#user-content-how-to-use-leonardi)
* [Compiling/Updating Moose](#user-content-compiling-moose)
* [Running Moose](#user-content-running-moose)


# How to use Leonardi
This will get you started: http://leonardi.unsw.wikispaces.net/Getting+Started

We also have a tutorial introducing you to Linux and HPC in general: http://cfdlab.unsw.wikispaces.net/file/detail/hpc-tutorial-gsoe9400.pptx

Connect to the cluster for example (using your proper zID) with
    
    ssh <username; e.g. z123456>@leonardi.eng.unsw.edu.au
    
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
    
# Compiling Moose

The following instructions allow you to install (download and compile) all required components to run redback on Leonardi:
* copy the following files from `redback/installation/Leonardi` to your home directory on Leonardi:
 *  `moose-dev-gcc`
 *  `.moose-profile`
 *  `test_redback.pbs`
 *  `install.sh`
* Edit `install.sh`. Change the value (0 or 1) of the three following flags at the top of the file, depending on what you want to do. The defaults (all three values set to 1) installs everything.
 * `DO_INSTALL_PREREQUISITES=0` to (not) install petsc 
 * `DO_COMPILE_LIBMESH=0` to (not) install libmesh
 * `DO_INSTALL_OR_UPDATE_MOOSE_REDBACK=0` to (not) install/update Moose and Redback
* make `install.sh` executable with `chmod u+x install.sh`
* run `install.sh` with `./install.sh` This should take about 45min.
* Test your installation by running a short redback benchmark: `qsub test_redback.pbs`
* Clean up. You can now delete the `tmp` directory, as well as the files `~/moose-dev-gcc`, `~/test_redback.pbs` and `install.sh`. Note that `.moose-profile` should stay!

`install.sh` goes through setting up the dependencies, then Moose and Redback. Note that this script is meant to be executed on the head nodes as the blades don't have CMake installed.

You might experience a pause in the script with the following prompt:
    
    ATTENTION! pax archive volume change required.
    Ready for archive volume: 1
    Input archive name or "." to quit pax.
    Archive name >
    
If this is the case, just type a dot (".") and press enter to continue. This problem arises from changes in libmesh and automake, which are independent projects from moose, so this prompt might or might (re-)appear in the future...

# Running Moose

## Running the precompiled version
the specific details are subject to change because it's not set up yet!

Probably it will be like this:

module load thomas/moose_module
qsub <jobfile_that_contains_your_simulation>

## Running your own compiled version
Once we have a clean version of install.sh, you will be able to run that in your own folder to generate a compiled Moose environment.

# Running Redback
Redback/doc/Leonardi/test_redback.pbs is an example job to run a simulation using Redback.