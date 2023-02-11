# Scripts
The folder `scripts/` contains a collection of tools to preprocess text files to train machine translation or generative language models.

## tsvsplit.py
Preprocess a TSV separated file containing aligned sentences in 2 languages. The Script will produce one file for each language. The files will be both saved with the name provided with the output option with the endings ```.l1``` and ```.l2```.

```python tsvsplit.py --output PATH/TO/OUTPUTFILE < PATH/TO/TSV-FILE```

## tsvjoin.py
Join more text files into a single tsv-separated one
```python tsvjoin.py PATH/TO/FILE_1 PATH/TO/FILE_2 > PATH/TO/TSV-FILE```


## clean.py
This step will remove xml tags from the corpus and apply some cleaning steps:
* enforce minimun and maximum length
* enforce a length ratio between the source and target sentence

This sped was inspired by the [cleaning script from the moses project](https://github.com/moses-smt/mosesdecoder/blob/master/scripts/training/clean-corpus-n.perl). 

This script will take as input either a normal text file or a tab separated file containing both source and translation text.

```python clean.py < PATH/TO/TSV-FILE > PATH/TO/TSV-CLEANED_FILE```

Options:  
```
--ratio N: maximum length difference between target and source sentence (Default:9)
--max-len N: maximum length for any sentence (source or target - Default: 70)
--min-len: minimum length for any sentence (source or target - Default: 1)
```

## chunk.py
This function is useful for language modeling. It takes a text file as input and chunks each line into sentences with N tokens.
If a sentence already has less than N tokens, nothing will happen.

```python chunk.py < PATH/TO/INPUTFILE > PATH/TO/OUTPUTFILE```


Options:  
```
--max-len: maximum length of each sentence (Default: 256)
```

## tokenizer.py
This step will prepare text files to be used as input for easymt.
The script will train a BPE (Byte Pair Encoding) Tokenizer using [huggingface's Tokenizer library](https://huggingface.co/docs/tokenizers/index)
```python tokenizer.py --model PATH/TO/MODEL.FILE < PATH/TO/INPUTFILE > PATH/TO/OUTPUTFILE```  

Options:
```
--size N: vocabulary size
--min-freq N: minimum frequency for a token
```

## split_dataset.py
Split a single text file in train, evaluation and test file.

```python split_dataset.py --output PATH/TO/OUTPUTFILE < PATH/TO/INPUTFILE```

Options:  
```
--train N: number of lines in the training file
--eval N: number of lines in the evaluation file
--test N: number of lines in the test file
```
Three files with endings ```.train``` ```.test``` and ```.eval```will be created

## detokenizer.py
This step reverses the preprocessing steps to create a readable output and assumes that the preprocessing models (truecaser, sentencepiece, subword) are located in the same directory as the file to be processed.  
```python detokenizer.py --model PATH/TO/TOKENIZER.MODEL < PATH/TO/FILE > PATH/TO/OUTPUTFILE```

Options:  
```
--upper: uppercase the first character in each sentence (line)
```

## replace_numbers.py
This step will try to replace the <num> tokens from the translated file using a reference file. Each line will be analyzed in both the translation and the reference and if the ammount of numbers in the reference corresponds to the amount of <num> tokens in the translation, the <num> tokens will be replaces the the scanned numbers.

```python replace_numbers.py PATH/TO/REFERENCE PATH/TO/TRANSLATION```

## evaluate.py
Evaluate the quality of a translation using the [sacrebleu](https://github.com/mjpost/sacrebleu)  
```python evaluate.py PATH/TO/REFERENCE PATH/TO/TRANSLATION```  

Options:  
```
-lc: compute BLEU score on lowercased texts
```


