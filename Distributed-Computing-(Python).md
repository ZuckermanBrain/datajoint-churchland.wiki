When you [auto populate](https://docs.datajoint.io/python/computation/01-autopopulate.html) an imported or computed table, DataJoint calls the `make()` function defined for the table for each key in the [key source](https://docs.datajoint.io/python/computation/02-keysource.html) and inserts the results into your table. If you are running DataJoint locally and simply run `table.populate()`, each call to `make()` under the hood will occur serially using your local compute resources. For tables with a large key source, it can be convenient to distribute these processes across multiple compute nodes.

DataJoint provides functionality for [distributed computing](https://docs.datajoint.io/python/computation/05-distributed-computing.html?highlight=distributed%20computing) by creating "job reservations" for each key in the table's key source. The job reservation prevents other processors from working on the same key. This can be enabled by calling `populate()` with the option `reserve_jobs=True`. To manage this process, DataJoint uses a `jobs` table for each schema. When a compute node begins working on a key, that key is inserted into the `jobs` table. If the process finishes without any errors, then the entry is removed from the `jobs` table. If the process returns unsuccessfully _for any reason_ (e.g., a bug in the code or the process was simply aborted) then the entry remains in the `jobs` table until it is deleted. This can be useful for debugging since the `jobs` table stores the error message and can be queried to retrieve the key that caused the error. This is important for distributed computing -- **mind your jobs table**. Be sure to read the [distributed computing documentation](https://docs.datajoint.io/python/computation/05-distributed-computing.html?highlight=distributed%20computing) for full details.

## Habanero

This section provides instructions for distributed computing in DataJoint using [Habanero](https://confluence.columbia.edu/confluence/display/rcs/Habanero+HPC+Cluster+User+Documentation). Start by connecting to Habanero via SSH:

```console
$ ssh <YOUR_UNI>@habanero.rcs.columbia.edu
```

### Setup an anaconda environment

```console
# Load the Anaconda environment module on Habanero.  This ensures that Anaconda is on your path and can be seen.
$ ml load anaconda

# Create a conda environment for the pipeline named "datajoint"
$ conda create -n datajoint python

# Activate the conda environment
$ source activate datajoint

# Install the Git repository by  prepending "git+" to a URL to the repository, which you can get by clicking the green "Code" button in Github.
(datajoint) $ pip install git+https://github.com/<YOUR_FORK>/datajoint-churchland.git
```

Notes:
- This step will only need to be completed once in full. After the conda environment has been created and the pipeline files installed, when you exit and reconnect to Habanero, you will just need to load the anaconda environment module (step 1) and activate the datajoint conda environment (step 3).
- When you create the conda environment in step 2, it will store the required files in your home directory. Habanero enforces a limit of 10 GB of disk usage and 100,000 files and subdirectories in your home directory. If you encounter an error such as `disk quota exceeded`, this is the problem. This can be caused by hidden files. In my experience, the directory `~/.felix` prevented the conda environment from creating; deleting this directory solved the issue.
- Repeat step 4 (pip install from GitHub) for any additional repositories that you work with.

### Make job scripts

You will need two scripts to submit a job to Habanero: a bash script that is submitted to the slurm scheduler and a python script that imports your table and calls "populate". Your bash script (call it `example.sh`) will look similar to [this example](https://confluence.columbia.edu/confluence/display/rcs/Habanero+-+Job+Examples#HabaneroJobExamples-PythonandJULIA) (modified below):

```console
#!/bin/sh
#
# Simple "Hello World" submit script for Slurm.
#
#SBATCH --account=zi # The account name for the job.
#SBATCH --job-name=HelloWorld # The job name.
#SBATCH -c 1 # The number of cpu cores to use.
#SBATCH --time=0-00:01 # The time the job will take to run (D-HH:MM)
#SBATCH --mem-per-cpu=1gb # The memory the job will use per cpu core.

module load anaconda

# Activate the conda environment that has the pipeline installed
source activate datajoint

# Command to execute Python program
python example.py

# End of script
```

where `example.py` will look like this:

```python
from churchland_pipeline_python import some_schema
some_schema.SomeTable.populate(reserve_jobs=True)
```

Notes:
- You will need to contact an admin about getting an account if you don't have one already.
- For debugging tests, it is recommended to add `#SBATCH --partition test` under the line in `example.sh` where the memory usage is declared. This will allow the job to be run immediately. There are stricter limitations on the number and duration of jobs that can be submitted to the test partition (see the [documentation](https://confluence.columbia.edu/confluence/display/rcs/Habanero+-+Submitting+Jobs#HabaneroSubmittingJobs-Test/DebugQueue) for details).

### Transfer job scripts and DataJoint credentials

Transfer `example.sh` and `example.py` to your home or scratch directory (it's usually not recommended to use your home directory for storage, due to the stricter limits, but since you'll only be working with text files that won't save any data, this shouldn't really be an issue).

Wherever you transfer those files, also transfer your DataJoint login credentials (use `dj.config.save_local()` to create the config file, as described [here](https://docs.datajoint.io/python/setup/01-Install-and-Connect.html)). After transferring it, for security, ensure that the config file is only readable/writable by your user by running 

```console
$ chmod 600 /path/to/dj_local_conf.json
```

### Submit job(s)

Now you just need to submit the jobs. You can submit a single batch job as

```console
$ sbatch example.sh
```

or an array of (e.g., 10) jobs as

```console
$ sbatch -a 1-10 example.sh
```

Notes:
- Each node will process as many keys as it can until either (a) all keys have been processed or (b) it hits an error or the time limit. If (b) happens, you will need to _check your DJ jobs table_ (see above). Delete the entries in the DJ job table if the issue was simply that the node(s) ran out of time. Otherwise, first fix the issue. Once you fix the issue and push the changes to GitHub, you will then need to upgrade your Habanero conda environment with the updated pipeline files.
- Since the compute nodes are not tethered to a particular set of parameters, you can very easily re-submit the same job array if not all of the keys were processed (after clearing the jobs table, as discussed in the previous point) and/or dial up the number of workers processing your table (e.g., by calling `sbatch -a 1-100 example.sh`). But, keep in mind that Habanero is a shared resource -- with great power, etc. etc.

### Upgrading your repo

To upgrade your repo(s), first increment the version number in the `setup.py` file and push the new file to GitHub. Then, in your activated conda environment on Habanero, run

```console
$ pip install --upgrade git+https://github.com/<YOUR_FORK>/datajoint-churchland.git
```

### Typical workflow

The above may seem like a lot of steps, but once you get your environment setup, it really goes pretty smoothly. Essentially all you will need to do is the following:
- Connect to Habanero, load anaconda and activate the datajoint environment
- Upgrade your repo if there are any changes (ensure that you incremented the version number in `setup.py` in your git commit!)
- Update/re-transfer your bash and python files
- Submit your batch job(s)
- Profit