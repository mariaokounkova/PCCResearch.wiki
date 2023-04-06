In order to plot waveforms from your simulations, there's already some code in [this repository](https://github.com/mariaokounkova/EDGB_Waveforms). You can check it out with 

```
git clone git@github.com:mariaokounkova/EDGB_Waveforms.git
```

Once you have the repository, you'll want to generate waveforms for various EdGB coupling parameters (see [this paper](https://arxiv.org/pdf/2001.03571.pdf)) using the instructions in [the README](https://github.com/mariaokounkova/EDGB_Waveforms#readme) to choose various values of beyond-GR parameters. 

If you run this on wheeler, you'll want to use the latest version of anaconda, by running `module unload python/anaconda2-4.1.1 && module load python/anaconda3-2019.10` 


Once you have the waveforms for the parameters you're interested in, you can plot the waveforms in an interactive [jupyter](https://jupyter.org/) session on your computer by running  

```
jupyter notebook AnalyzeEDGBWaveforms.ipynb
```

in the terminal, which will open a new jupyter notebook in your browser. If you prefer to work on wheeler, you can open a jupyter notebook on wheeler following [the instructions here](https://github.com/sxs-collaboration/WelcomeToSXS/wiki/Wheeler#jupyter-notebooks)

Try to reproduce Fig. 2 in [this paper](https://arxiv.org/pdf/2001.03571.pdf)! 

