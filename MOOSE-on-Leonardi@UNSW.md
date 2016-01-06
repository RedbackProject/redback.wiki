Leonardi is a HPC cluster from the Faculty of Engineering at UNSW.  This page documents how to compile and run Moose on it.

# How to use Leonardi
This will get you started: http://leonardi.unsw.wikispaces.net/Getting+Started

Connect to the cluster for example (using your proper zID) with
    
    ssh <username; e.g. z123456>@leonardi.eng.unsw.edu.au
    
To run MOOSE/Redback jobs on Leonardi, more fancy scripting tips can be found:
* [regarding PBS](https://wiki.hpcc.msu.edu/display/hpccdocs/Advanced+Scripting+Using+PBS+Environment+Variables) (external link)
* [regarding mpirun](https://www.open-mpi.org/doc/v1.8/man1/mpirun.1.php) (external link)

Basically, to submit a job:
    
    qsub <jobscript_filename>
    
To track status of jobs:
    
    qstat -u <username; usually zID>
    
To delete a job:
    
    qdel <job id; get this from qsub/qstat>
    

# Compiling Moose

# Running Moose

## Running the precompiled version

## Running your own compiled version

# Running Redback