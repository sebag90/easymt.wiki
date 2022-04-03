# EASYMT
Easymt is a small library to train neural language and machine translation models.  
The goal of easymt is to create a small library that only relies on pytorch and text files to train a model.  
External libraries are only needed for the preprocessing steps and for the evaluation. These, however, are optional and can be executed with other scripts as long as the text files are in the right format.
Thanks to gradient accumulation it is also possible to train a model on a low resource machine and simulate bigger batch sizes.

## install

All requirements are saved in environment.yml  

* install [Miniconda](https://docs.conda.io/en/latest/miniconda.html)
* cd into the root directory of this repository
* create a new environment from the environment.yml file
```
conda env create -f environment.yml
```

* activate the new environment
```
conda activate easymt
```

## neural machine translation
With easymt it's possible to train models based on a recurrent neural network with or without attention and transformer models
![](https://github.com/sebag90/easymt/blob/main/imgs/mt.png)

## neural language modeling
Right now it's only possible to train generative transformer models
