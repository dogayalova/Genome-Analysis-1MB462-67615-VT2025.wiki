### The most common errors encountered

- Specifying the version of the module while **module load ******. To check the version, module spider *** is used.
- I checked the status of my job in UPPMAX with the command **"squeue -M snowy -u doya3905"**. Not specifying the -M can cause trouble.
- Most of the modules used require the module bioinfo-tools to be loaded first.
- Specifying **"#SBATCH --mail-type=ALL"** is useful to be notified about the status of your job. 
