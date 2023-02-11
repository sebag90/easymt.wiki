# EasyMT
```easymt.py``` is the script needed to train a model and has following functions:

## configuration file
```
[DATA]

this section contains the paths to the text files used during training:
- train data set (one sentence per line)
- evaluation data set (one sentence per line)
- vocabulary files: each file contains a list of words (one word per line)

src_train = path/to/train.src
tgt_train = path/to/train.tgt (same as src_train for language generation) 
src_eval = path/to/eval.src
tgt_eval = path/to/eval.tgt (same as src_eval for language generation)
src_vocab = path/to/vocab.src
tgt_vocab = path/to/vocab.tgt (same as src_vocab for language generation)

[MODEL]
task = the task to train the model: {translation, language generation}
type = architecture: {rnn, transformer}
source = abbreviation of the source language
target = abbreviation of the target language
encoder_layers = number of layers in the encoder
decoder_layers = number of layers in the decoder
max_length = maximum sentence length (int)
uniform_init = value (float) for uniform initialization of weights
               (only for RNN models, transformers are initialized using xavier initialization)
shared_embedding = use the same embedding layer for the encoder and decoder {True, False}

[RNN]
hidden_size = size of the RNN layer
word_vec_size = size of the embedding layer
attention = type of attention {dot, general, None}
bidirectional = bidirectionality of the encoder {True, False}
rnn_dropout = dropout value (float) for the RNN
attn_dropout = dropout value (float) for the attention layer
input_feed = if True the vector of the generated word at timestamp t will be concatenated to
             the input word vector at timestamp t_1 {True, False}

[TRANSFORMER]
d_model = dimension of the model and word embedding vectors
heads = number of heads to be used in the multiheaded attention module
dim_feedforward = size of the feed forward neural network 
attn_dropout = dropout value (float) for the scaled dot product in the multi head attention
residual_dropout = dropout value (float) applied after the last linear layer in the multi head attention

[TRAINING]
print_every = how often the script should print an update to the console
steps = total number of training steps
batch_size = size of the batches used during training (0 < batch_size <= step_size). 
             If this number is smaller than the step_size, the model will be trained using
             gradient accumulation to simulate larger batch sizes that so not fit into memory
step_size = number of instances used to perform a training step
optimizer = type optimizer{noam, adam, SGD}
learning_rate = learning rate value (float)
lr_reducing_factor = the reducing factor for the scheduler of the optimizer (reduce on plateau)
patience = patience of the scheduler before reducing learning rate
noam_factor = noam factor (float) for the noam optimizer
warm_up = warm up steps for the noam optimizer
save_every = after how many steps (int) a checkpoint should be saved during training
teacher = RNN will be trained with a teacher_ratio probability of using teacher feeding 
          (the generation of the word at timestep t_1 will be based on the actual label
          of timestep t instead of the generated word) at each step
teacher_ratio = probability of using teacher feeding during training of RNNs
valid_steps = how often (in steps - int) the model should run on the evaluation dataset
label_smoothing = smoothing value (float) used in the MaskedLoss function
gradient_clipping = gradient clipping value (float) used during training
```




## build vocabulary
This script will process 2 files and create 2 vocabulary files for the model.
It is possible to restrict the number of lines and/or the minimum frequency for a token to be included in the vocabulary. The ending of the file (es. ```.en``` will be used as language of the file)

```python easymt.py vocab --n-sample N --min-freq N < PATH/TO/FILE ```
```
--min-freq: minimum frequency of a token to be included in the vocabulary (Default: 2)
--n-sample: number of lines used to build the vocabulary (0 = full corpus, Default: 0)
```
```FILE```can either be a text file or a tokenizer trained model.
This function will create tab separated file where each line has the structure: ```word \t frequency```
The frequency is, however, not used in further steps and a text file with one word per line will be enough to train a model with easymt


## prepare batched data set
With this function it is possible to preprocess the data set and prepare a plain text files with sentences already preprocessed and ordered based on their length to create consistent batches. This step will lower the memory footprint of the training script since sentences are read from the file one batch at the time. While working with a batched data set it is possible to change the dimension of the batch, but the entire data set won't be shuffled once the end of the file is reached. A batched file is a tab separated file where each line is:
* machine translation: ```source sentence \t target sentence```
* language model: ```sentence \t sentence``` 

```python easymt.py batch PATH/TO/CONFIG.INI --max N --output-max PATH/TO/MAX_OUTPUTFILE > OUTPUTFILE ```
with the ```--max```and ```--output-max```flags you can save an extra file containing the N longest sentences in the data set to run some experiments about memory usage.

## train model

To train a model it is necessary to specify the parameters in the configuration file and pass this as argument to the script.
It is also possible to resume training on a pretrained model and to used a batched file as input for the model.
With the ```--mixed```option you will run training in mixed precision.

```python easymt.py train PATH/TO/CONFIG.INI --resume MODEL --batched PATH/TO/BATCHED-FILE --mixed```


## translate text
Once a model has been trained, it is possible to use it to translate a file or generate sentences using beam search

```python easymt.py batch-dataset --model PATH/TO/TRAINED-MODEL --beam BEAM-SIZE --verbose --alpha > PATH/TO/OUTPUT-FILE ```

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


