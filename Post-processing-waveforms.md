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
python3 Extrapolate_scri.py [waveform_file]
```

on your waveform file. You'll want to do this for `rPsi4_FiniteRadii_CodeUnits.h5`. 

You'll also want to do this for `rDeltaPsi4_FiniteRadii_CodeUnits.h5`, for which you'll want to edit `Extrapolate_scri.py` to include this filetype in the `RunExtrapolation()` method, so that it looks like

```
  # Infer file contents from the file name
  if re.match("^rh_FiniteRadii_CodeUnits\.h5$", Filename):
    OutFile = "rhOverM_Asymptotic_GeometricUnits.h5"
 elif re.match("rDeltaPsi4_FiniteRadii_CodeUnits\.h5$", Filename):
    OutFile = "rMDeltaPsi4_Asymptotic_GeometricUnits.h5"
  elif re.match("rPsi4_FiniteRadii_CodeUnits\.h5$", Filename):
    OutFile = "rMPsi4_Asymptotic_GeometricUnits.h5"
  elif re.match("r2Psi3_FiniteRadii_CodeUnits\.h5$", Filename):
    OutFile = "r2Psi3_Asymptotic_GeometricUnits.h5"
  elif re.match("r3Psi2_FiniteRadii_CodeUnits\.h5$", Filename):
    OutFile = "r3Psi2OverM_Asymptotic_GeometricUnits.h5"
  elif re.match("r4Psi1_FiniteRadii_CodeUnits\.h5$", Filename):
    OutFile = "r4Psi1OverM2_Asymptotic_GeometricUnits.h5"
  elif re.match("r5Psi0_FiniteRadii_CodeUnits\.h5$", Filename):
    OutFile = "r5Psi0OverM3_Asymptotic_GeometricUnits.h5"
  else:
    assert False, "Cannot infer type of file '{}'".format(Filename)

```

