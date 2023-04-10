## Making initial data

The first step in running your own simulation is making initial data - setting up the initial conditions for the spacetime at t = 0. 
![Screen Shot 2023-03-27 at 11 45 07 AM](https://user-images.githubusercontent.com/7816556/228037103-03e4847a-0ebc-4118-afac-3fefe0198599.png)

In order to do this using SpEC on wheeler, first make sure that you source the SpEC environment using

```source ~/spec/MakefileRules/this_machine.env```

and add the SpEC executables to your bin using 

```PATH=$PATH:~/spec/Support/bin```

in the terminal, where `spec` is the directory where you have SpEC checked out and compiled. You can also add these lines to your `.bashrc` file in your home directory so that you don't have to run them every time (and then put `. ~/.bashrc` in your `.profile` file in your home directory)!

To run a simulation, we do this in our _data_ directory (not our home directory), which is in

```/panfs/ds09/sxs/YOUR_USERNAME```

go into this directory, and make a new directory for your simulation with a nice name using 

```mkdir MY_SIMULATION```

and then go into that directory. 

Now, we'll prepare initial data in our `MY_SIMULATION` directory (make sure you're in this directory!) using the command (provided you've sourced the SpEC environment above), using 

```PrepareID -t bbh2 -reduce-ecc```

which will prepare binary black hole initial data while reducing eccentricity of the initial orbit. This will create a `Params.input` file in the `Ecc0` directory, which you'll want to modify for the desired parameters of your simulation. 

We'll want to set the options below: (make sure that you have `Evolve = 0`!) 

```
# Set the initial data parameters

# Orbital parameters
$Omega0 = ;
$adot0 = ;
$D0 = ;

# Physical parameters (spins are dimensionless)
$MassRatio = YOUR_MASS_RATIO;
@SpinA = (0,0,0);
@SpinB = (0,0,0);

# Evolve after initial data completes?
$Evolve = 0;

# IDType: "SKS", "SHK", "SSphKS" or "CFMS".
$IDType = "SKS";
```

Where we can choose `Omega0`, `adot`, and `D0` using the script

```ZeroEccParamsFromPN -h```

which will give you the help options. We'll want to set it with `--NOrbits 10` or so, so we can do five or so orbits

```ZeroEccParamsFromPN --q YOUR_MASS_RATIO --chiA 0,0,0 --chiB 0,0,0 --NOrbits 10```

this will give you values of `Omega0`, `adot`, and `D0` to use in the file. Also record the estimated merger time below! 

Modify Params.input as specified above
You should not have to modify any other files but can do so if necessary.
Afterwards run `./StartJob.sh` to submit the initial data job.

Then you can check the progress of your job using 

```ShowQueue```

or the more advanced commands [here](https://github.com/sxs-collaboration/WelcomeToSXS/wiki/Wheeler#job-manager)
## PCC Simulations

Specify below the parameters you have chosen, the estimated merger time of your simulation, the estimated number of cycles for your simulation, as well as the directory it's located in on wheeler

1. Example student, q = 1.0, chi_1 = 0,0,0, chi_2 = 0,0,0, t_merger = 1500 M, cycles = 5 (or something like this!), 
