# SBI-aux-obs

This repository illustrates the "auxiliary observable trick" presented in [https://arxiv.org/abs/2507.22990](https://arxiv.org/abs/2507.22990), which allows to build an effective simulator for any explicit likelihood using samples from  a previously converged MCMC un. These effective simulations can be directly used for combined analysis within the SBI framework, or to train fast likelihood emulators for classical sampling-based inference. 

The repository includes: 
- A folder `Pl18TTTEEE_lens`. It contains the chain files from a MCMC analysis of _Planck 2018_ data (TTTEEE+lensing) assuming the flat LCDM model. It was obtained with `MontePython` ([https://github.com/brinckmann/montepython_public](https://github.com/brinckmann/montepython_public)) using a Metropolis algorithm.
  
- A Jupyter notebook `Planck_MNRE.ipynb`. It builds an **effective _Planck_-LCDM simulator** with the samples stored in the MCMC files. These effective simulations are then used to perform cosmological inference with Marginal Neural Ratio Estimation (**MNRE**), via the `Swyft` package ([https://github.com/undark-lab/swyft](https://github.com/undark-lab/swyft)).
  
- A Jupyter notebook `Planck_NLE.ipynb`. It builds an **_Planck_-LCDM likelihood emulator** using the MCMC-based effective simulations and Neural Likelihood Estimation (**NLE**), via the `sbi` package ([https://github.com/sbi-dev/sbi](https://github.com/sbi-dev/sbi)). The likelihood emulator is then embeded within the `Nautilus` nested sampler ([https://github.com/johannesulf/nautilus](https://github.com/johannesulf/nautilus)) to perform fast cosmological inference.

The notebooks additionally rely on a few other packages, including `PyTorch` ([https://pypi.org/project/torch/](https://pypi.org/project/torch/)), `Joblib` ([https://pypi.org/project/joblib/](https://pypi.org/project/joblib/)) and `GetDist` ([https://pypi.org/project/getdist/](https://pypi.org/project/getdist/)).
