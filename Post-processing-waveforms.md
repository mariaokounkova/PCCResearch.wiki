### After your simulation is complete...

Once you have the waveforms, you can use the sxs catalog tools to extrapolate them! On wheeler, you'll want to check out the sxs catalog repository, with

```
git clone git@github.com:sxs-collaboration/CatalogAnalysis.git
```

In order to have the correct version of python libraries, you'll want to unload your current version of anaconda with 

```
which conda
```
which on wheeler is usually `anaconda2-4.1.1`

You'll want to unload it and load a version of anaconda for `python3` with 

```
module unload python/anaconda2-4.1.1 && module load python/anaconda3-2019.10
```

then you'll be able to run, in `CatalogAnalysis/Extrapolation`, 

```
Extrapolate_scri.py 
```

on your waveform file 



