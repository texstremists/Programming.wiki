# Sending jobs to a cluster

The workflow described here was tried on the [Hydra cluster](https://hpc.ulb.be/hydra.php) of ULB/VUB by sending a MATLAB job. However, the described method is general enough to be usable on other clusters as well with different programming languages.



## Necessary programs on the host side

- scp

  Used to send files from the host to the cluster and fetch the simulation results from the cluster. On Windows, [WinSCP](https://winscp.net/) can be used.

- ssh

  For secure log in.




## Necessary programs and facilities on the cluster

- MATLAB (or other language of your preference)

- job scheduler

  If you want to run the same code with different input data (SPMD), each instance running on a different node of the cluster, you can automate the process by parametrizing the inputs with the job array ID. The job scheduler must have an environment variable which returns the job ID. Hydra uses uses [PBS](https://en.wikipedia.org/wiki/Portable_Batch_System). Other clusters can use a different job scheduler. E.g. the new cluster of [ECN](https://ici.ec-nantes.fr/hpc/primer) uses [Slurm](https://slurm.schedmd.com/), but the concept is similar (Slurm also [supports](https://slurm.schedmd.com/job_array.html) job arrays, what we need in this tutorial. A conversion can be found [here](https://hpc.nih.gov/docs/pbs2slurm.html)).




## Copy the toolbox to the cluster

In WinSCP, just drag and drop the whole **myToolbox** directory from the host to the cluster. Using the command line:

```shell
scp -pr myToolbox <username>@hydra.ulb.ac.be:myToolbox
```

Here, the `r` flag indicates that we want recursive copy (i.e. copy all files from the **myToolbox** directory), while the `p` flag preserves all modification times, permissions, etc.

*Remark*: If you obtained **myToolbox** by cloning it from a remote git repository, you have a hidden .git directory. It contains many files, which are not needed for the code to run. You can exclude them from copying to the cluster. Unfortunately, `scp` cannot do it, however, you can set an exclude rule in WinSCP or use `rsync` on Linux.




## Logging in

You must first log in. This is done by

```shell
ssh <username>@hydra.ulb.ac.be
```

After giving your password, you see the following welcome message:

![](https://github.com/texstremists/Programming/blob/images/wiki/wellcomeScreen.png)

Alternatively, using WinSCP, you can log in by choosing the SCP file protocol, giving the `hydra.ulb.ac.be` host name and your user name. In my case, this is *zcsati*.



## Steps for [SPMD](https://en.wikipedia.org/wiki/SPMD)

There are four main ingredients to run the same program on $N$ nodes with $N$ different input data.

### 1. Job file

This is a shell script providing the settings for the allocation of resources (requested wall time, number of nodes, memory, etc.) on the cluster and calling the helper function with four parameters: the output directory and the job array index. The output directory is the main directory where the simulation results are written.

Example: 

```shell
#!/bin/bash

# Assumptions:
# - this script and your toolbox are in the $HOME directory
# - the `jobhelper` MATLAB function, the simulation function and the parameter text file
#   are in the main directory of your MATLAB toolbox
# - the simulation function has the same name as that of the job
# 
# Usage:
# - give a name to your job below with `#PBS - N <jobname>`
# - provide the name of your toolbox (under `User settings`)
# - provide the name of your parameter file (under `User settings`)
# - change the PBS directives for your needs


# PBS directives used to control the resources and the output
#PBS -N myJob # must be the same as the simulation file name and must not contain dashes
#PBS -l walltime=2:00:00  # requested wall time
#PBS -l mem=3gb           # allocated memory on each node (for single-core computations)
#PBS -o $PBS_JOBNAME.out  # name of the output log file
#PBS -e $PBS_JOBNAME.err  # name of the error log file
#PBS -m bea               # send e-mail notification when the jobs start, end, and abort
#PBS -t 1-6               # number of jobs in the job array (6 in this example)

# User settings
toolboxName="yourToolbox"
paramValues="yourParam.txt"
removeJavaLogs=true
removeOutputLogs=false
removeErrorLogs=false

# Create an output directory for the results
outputDir="$PBS_O_WORKDIR/Output"
if [ ! -d $outputDir ]; then
   mkdir $outputDir
fi

# Start MATLAB from the main directory of the toolbox
cd $toolboxName
module load MATLAB/2017a    # modify if you want to use another version of MATLAB
jobname=${PBS_JOBNAME%-*}   # trim the dash and the array number automatically appended
matlab -nosplash -nodesktop -r "jobhelper $paramValues $outputDir $PBS_ARRAYID $jobname"

# Clean up the java log files which do not contain anything useful
if [ "$removeJavaLogs" = true ] && [ -f $HOME/java.log.* ]; then
   rm $HOME/java.log.*
fi
if [ "$removeOutputLogs" = true ]; then
   rm $HOME/$PBS_JOBNAME.out-$PBS_ARRAYID*
fi
if [ "$removeErrorLogs" = true ]; then
   rm $HOME/$PBS_JOBNAME.err-$PBS_ARRAYID*
fi

exit
```



### 2. File containing the parameter values

This small file is recommended to be a plain text file so as to be human readable and program independent. It contains $N$ values for a given parameter. Example:

```
2 10 50 100 1000 10000
```



### 3. Helper function

The role of the helper function (let us call it `helper`) is threefold:

- create a subdirectory on each node within the main output directory
- read the parameter file and obtain the parameter value corresponding to the job array index
- call the simulation function with the parameter value

Example:

```matlab
function jobhelper(paramFile, outputDir, jobIdx, jobName)
%JOBHELPER  Manages batch processing for an array of batch jobs
%   Syntax: JOBHELPER(PARAMFILE, OUTPUTDIR, JOBIDX, JOBNAME)
%   JOBHELPER is a driver for running a simulation on an array of nodes of a
%   cluster. The job scheduler should pass the following inputs to JOBHELPER:
%       PARAMFILE: ASCII file containing an array of parameter values delimited
%                  by whitespaces. JOBIDX must not be greater than the number of
%                  parameters.
%       OUTPUTDIR: main output directory where the results are written. 
%                  JOBHELPER creates a subdirectory in it based on the job index
%       JOBIDX:    current job index, typically an environment variable gives it
%       JOBNAME:   name of the job, JOBHELPER calls a function of this name
%   
%   Example:
%       jobhelper('paramValues.txt', pwd, 2, 'testSim');
%   
%   See also  TESTSIM
%   
%   Zoltan Csati
%   03/08/2018


if exist(outputDir, 'file') == 0
    mkdir(outputDir);
end

% Create a subdirectory for the current job
if isnumeric(jobIdx)
    jobIdx = num2str(jobIdx);
end
subDirName = [jobName, '-', jobIdx];
fullPath = fullfile(outputDir, subDirName);
mkdir(fullPath);

% Extract the parameter value corresponding to the current job index
paramVector = dlmread(paramFile);
jobIdx = str2double(jobIdx);
assert(jobIdx <= numel(paramVector), 'jobhelper:tooManyJobs', ...
    'More jobs than parameter values. Check your job script.');
paramValue = paramVector(jobIdx);

% Call the simulation file with the current parameter value
feval(jobName, fullPath, paramValue);

end
```



### 4. Simulation file

The prototype of the simulation function is the following:

```matlab
function simulation(outputDir, paramValue)
   1. Perform the simulation with paramValue
   2. Write the output to the subdirectory of outputDir
end
```

Example: 

```matlab
function testSim(outputDir, paramValue)
%TESTSIM  Mimics simulation.
%   TESTSIM(OUTPUTDIR, PARAMVALUE) performs a test simulation with PARAMVALUE
%   and plots the result to OUTPUTDIR.
%   This function shows the prototype of a real simulation function.
%   
%   Example:
%       testSim('.', 4); % writes the output image to the current directory
%   
%   See also  JOBHELPER
%
%   Zoltan Csati
%   02/08/2018

rng('shuffle');
plot(rand(paramValue));
saveas(gcf, fullfile(outputDir, ['testPlot-', num2str(paramValue), '.png']));
close(gcf);
```



---

*Remark 1*: Note that we only pass one parameter to the `simulation` function, even if our problem depends on several parameters. The reason behind this is that one wants to see the effect of one parameter at a time when performing parameter sweep. The other parameters are fixed in `simulation`. If we want to investigate the effect of another parameter, we just fix the previous one and change the parameter file to hold the new parameter values.

*Remark 2*: The structure used above allows to use `simulation` in the interactive mode of MATLAB without any change. Moreover, the method is general in the sense that the `helper` function needs not be changed at all when a different simulation is run.

---

There is ample [documentation](https://hpc.ulb.be/documentation/index.html) for using the clusters available at the ULB and at the VUB. All the tutorials are available from the [training material](https://hpc.ulb.be/documentation/training_material.html#training-courses) section. The [FAQ](https://hpc.ulb.be/documentation/faq.html) is a good summary. The up-to-date commands available on the clusters are found in the [HPC presentation](https://owncloud.vub.ac.be/index.php/s/a3VwCmu8Gk8kA4X#pdfviewer). The latest documentation can be compiled from their [Github page](https://github.com/hpcugent/vsc_user_docs).

The commands I used most often are the following.



## Job management

The Hydra cluster uses [PBS](https://en.wikipedia.org/wiki/Portable_Batch_System) for job scheduling. 

| Command            | Description                              |
| ------------------ | ---------------------------------------- |
| `qsub <jobScript>` | [submit](http://www.dartmouth.edu/~rc/HPC/man/qsub.html) a job described in `jobScript` |
| `qstat`            | [status information](http://www.dartmouth.edu/~rc/HPC/man/qstat.html) on the jobs |
| `qstat -a`         | additional information                   |
| ``qdel <jobID>``   | [delete](http://www.dartmouth.edu/~rc/HPC/man/qdel.html) the job with ``jobID`` |



## PBS directives

The directives are given as comments (i.e. preceeded by #) and must be put to the beginning of the shell script.

| Directive                    | Description                              |
| ---------------------------- | ---------------------------------------- |
| `PBS -N <jobname>`           | name of the job                          |
| `PBS -o <outputFileName>`    | specify custom job output file           |
| `PBS -e <errorFileName>`     | specify custom job error file            |
| `PBS -l walltime=<HH:MM:SS>` | requested wall time                      |
| `PBS -l mem=<num>gb`         | shared memory; ignored if the number of nodes is not 1 |
| `PBS -l nodes=<N>:ppn=<M>`   | request `N` nodes and `M` processors (cores) per node |
| `PBS -l nodes=<N>:ppn=all`   | request `N` nodes with all available cores in it |
| `PBS -ncpus=<M>`             | number of processors to use for a shared memory job |
| `PBS -l file=<num>gb`        | reserve a fixed amount of disk space     |
| `PBS -m bea`                 | e-mail alert at (b)eginning, (e)nd and (a)bortion of execution |
| `PBS -M <e-mail>`            | send e-mail to an alternative (e.g. non-ULB) address |



## PBS environment variables

When a batch job starts, PBS environment variables are available. I found the following PBS the most useful.

| Environment variable | Description                              |
| -------------------- | ---------------------------------------- |
| `PBS_JOBNAME`        | name of the job                          |
| `PBS_O_HOME`         | value of the HOME variable in which qsub was executed |
| `PBS_O_WORKDIR`      | absolute path to the current working dir in which qsub was executed |
| `PBS_JOBID`          | job ID assigned by the scheduler; the same ID is shown by `qstat` |
| `PBS_JOBNAME`        | job name provided by `PBS -N <jobname>`  |
| `PSB_ARRAYID`        | integer, associated to a certain job in an array of jobs |

The full list of the directives can be found in the [documentation]() or can be obtained by submitting the following job:

```shell
#!/bin/bash -l

#PBS -t 1-2
env | grep PBS > pbsEnvVars
```

Here, `#PBS -t` was used so as to extract the `#PSB_ARRAYID` environment variable as well.



## Monitoring submitted jobs

[htop](https://hisham.hm/htop/) is installed on the cluster and shows the resource usage in real time. Your current quota can be viewed by `myquota` and the used resources by `myresources`. The output file also contains statistics about the used resources.