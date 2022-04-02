# what it does
```easymt.py``` is the script needed to train a model and has following functions:

## build vocabulary
This script will process 2 files and create 2 vocabulary files for the model.
It is possible to restrict the number of lines and/or the minimum frequency for a token to be included in the vocabulary. The ending of the file (es. ```.en``` will be used as language of the file)

```python easymt.py build-vocab PATH/TO/FILE1 PATH/TO/FILE2 --n-sample N --min-freq N ```
```
--min-freq: minimum frequency of a token to be included in the vocabulary (Default: 2)
--n-sample: number of lines used to build the vocabulary (0 = full corpus, Default: 0)
```
This function will create tab separated file where each line has the structure: ```word \t frequency```
The frequency is, however, not used in further steps and a text file with one word per line will be enough to train a model with easymt


## prepare batched data set
With this function it is possible to preprocess the data set and prepare a plain text files with sentences already preprocessed and ordered based on their length to create consistent batches. This step will lower the memory footprint of the training script since sentences are read from the file one batch at the time. While working with a batched data set it is possible to change the dimension of the batch, but the entire data set won't be shuffled once the end of the file is reached. A batched file is a tab separated file where each line is:
* machine translation: ```source sentence \t target sentence```
* language model: ```sentence \t sentence``` 

```python easymt.py batch-dataset PATH/TO/CONFIG.INI --output PATH/TO/OUTPUTFILE ```

## train model

To train a model it is necessary to specify the parameters in the configuration file and pass this as argument to the script.
It is also possible to resume training on a pretrained model and to used a batched file as input for the model.

```python easymt.py train PATH/TO/CONFIG.INI --resume MODEL --batched PATH/TO/BATCHED-FILE ```


## translate text
Once a model has been trained, it is possible to use it to translate a file or generate sentences using beam search

```python easymt.py batch-dataset PATH/TO/INPUT-FILE PATH/TO/TRAINED-MODEL --beam BEAM-SIZE --verbose --alpha ```

```
--beam N: size of the beam (Default: 5)
--verbose: if used the script will print to the terminal each of the N best sentences generated
           where N the number of beams is
--apha: alpha is an hyperparameter to penalize repetitions in generated sentences by adding a 
        penalty to the probability of the sentence according to the formula: alpha * n_repetition
        where n_repetition is the number of times any particular set of token is repeated in the sentence (default: 0)
```
The input file must be preprocess using the same steps used for the training data and is a simple text file where each line is:
* machine translation: source sentence
* language modeling: initial context


### Example of repetition penalty:
this is a sentence with some repetition with some repetition

Repeating patterns:
* sentence with: 2
* sentence with some: 2
* sentence with some repetition: 2
* with some: 2
* with some repetition: 2
* some repetition: 2

extra_cost = 6*(2*aplha)


