# Repo
https://github.com/hil-se/SPORC

# Cite this!!!
```
@misc{https://doi.org/10.34788/0s3g-qd15,
doi = {10.34788/0S3G-QD15},
url = {https://www.rit.edu/researchcomputing/},
author = {{Rochester Institute of Technology}},
title = {Research Computing Services},
publisher = {Rochester Institute of Technology},
year = {2019} }
```

# Mail Research Computing    
* Mail rc-help@rit.edu and mention you are joining Dr. Zhe Yu’s team (account: loop and hilse)
* They will send a ticket and give access.
* To use SPORC from Windows: Install PuTTY
* For help, join their slack channel: https://rit.enterprise.slack.com/?redir=%2Fr-t1326465821221%3Fredir%3D%252Fmessages

# Using from MAC/Linux
* Open the terminal application. On Linux search for terminal or find it on your application dashboard. 
* On the command line run: ssh RITusername@sporcsubmit.rc.rit.edu      
* On your first time connecting, your will be asked to recognize the authenticity of the host. Click yes.      
* Enter your RIT password and now your are connected.

# Terminal
Through the terminal you will do most of the work for your research with Research Computing, including creating and editing files, loading software, and running jobs. If you have never used a terminal before, start by learning some Basic Unix Commands and how to use a Text Editor.

# Transferring Files
Linux and Mac users have a built-in command for transferring files over SSH, but there are applications available for every platform to do the same thing. RC currently provides documentation for using FileZilla

# Loading Packages
## Spack Find
Use $ spack find py-(package_name) to find the package/dependency name. And add 
## Spack Load
Spack greatly simplifies handling dependencies. The loading of a package with the spack load command will also load all of the packages dependencies. The spack load command uses the syntax:  $ spack load packagename

# Creating a job

The typical way of creating a job is to write a submission script. A submission script is a shell script, e.g. a Bash script, whose comments, if they are prefixed with SBATCH, are understood by Slurm as parameters describing resource requests and other submissions options. A list of basic sbatch commands can be found on our Slurm Basic Commands page. A complete list of sbatch commands is available in the Slurm sbatch documentation and the manual page for sbatch.

# Submitting a job
`sbatch script.sh`

# Viewing jobs
`squeue --user [USERNAME]`

# Cancelling jobs
`scancel [job_id]`

## Using sinteractive
* sinteractive allows a user to submit a job that can be interacted with while running.
* In your terminal:    `sinteractive`     
* You will be prompted with several questions about your job(Account name, memory required, time required), answer them to submit your job.     
* Your job will be submitted and you should be granted an interactive batch session         
* If you receive an error regarding an inability to display, you need to enable x11 forwarding, or follow the next set of commands
* When you are done with your sinteractive session make sure to exit to free up those resources! Simply type exit or logout into the terminal;

## Using Slurm
Slurm is a resource manager and job scheduler designed to do just that, and much more.
`sinfo` lists the partitions that are available
`squeue` command shows the list of jobs which are currently running
`sbatch` submission_file-name.sh

Complete slurm documentation can be found here: https://wiki.rit.edu/display/rc/Slurm+Quick+Start+Tutorial








