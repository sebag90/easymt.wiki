# TXTR
```texter.py``` is a collection of functions to preprocess text files to train machine translation or language models.

## tsvsplit
Preprocess a TSV separated file containing aligned sentences in 2 languages. The Script will produce one file for each language. The files will be both saved with the name provided with the output option with the endings ```.l1``` and ```.l2```.

```python txtr.py split --output PATH/TO/OUTPUTFILE < PATH/TO/TSV-FILE```

## tsvjoin
Join more text files into a single tsv-separated one
```python txtr.py split PATH/TO/FILE_1 PATH/TO/FILE_2 > PATH/TO/TSV-FILE```


## Clean
This step will remove xml tags from the corpus and apply some cleaning steps:
* enforce minimun and maximum length
* enforce a length ratio between the source and target sentence

This sped was inspired by the [cleaning script from the moses project](https://github.com/moses-smt/mosesdecoder/blob/master/scripts/training/clean-corpus-n.perl). 

This script will take as input either a normal text file or a tab separated file containing both source and translation text.

```python txtr.py clean < PATH/TO/TSV-FILE > PATH/TO/TSV-CLEANED_FILE```

Options:  
```
--ratio N: maximum length difference between target and source sentence (Default:9)
--max-len N: maximum length for any sentence (source or target - Default: 70)
--min-len: minimum length for any sentence (source or target - Default: 1)
```

## Chunk
This function is useful for language modeling. It takes a text file as input and chunks each line into sentences with N tokens.
If a sentence already has less than N tokens, nothing will happen.

```python txtr.py chunk < PATH/TO/INPUTFILE > PATH/TO/OUTPUTFILE```


Options:  
```
--max-len: maximum length of each sentence (Default: 256)
```

## Tokenize
This step will prepare text files to be used as input for easymt.
There are 2 mutually exclusive options:
* [Sentencepiece](https://github.com/google/sentencepiece): this option will use Google's sentencepiece library to preprocess the text files.
* [Sacremoses](https://github.com/alvations/sacremoses) and [subword splitting](https://github.com/rsennrich/subword-nmt)  
  Preprocess a data set by:  
  * normalizing punctuation
  * tokenizing the text
  * truecasing
  * applying subword encoding (optional)

```python txtr.py tokenize --model PATH/TO/MODEL.FILE --language LANG < PATH/TO/INPUTFILE > PATH/TO/OUTPUTFILE```  

Options:
```
--bpe N: number of subword splittings
--max-lines N: maximum number of lines used to train the preprocessing models (sentencepiece, truecaser, subword splitter)
--SP N: vocabulary size for the sentencepiece model (this option will process the text file using google's sentencepiece)
--replace-nums: number will be replaces by the <num> token
```

## Split data set
Split a single text file in train, evaluation and test file.

```python txtr.py split --output PATH/TO/OUTPUTFILE < PATH/TO/INPUTFILE```

Options:  
```
--train N: number of lines in the training file
--eval N: number of lines in the evaluation file
--test N: number of lines in the test file
```
Three files with endings ```.train``` ```.test``` and ```.eval```will be created

## Decode

This step reverses the preprocessing steps to create a readable output and assumes that the preprocessing models (truecaser, sentencepiece, subword) are located in the same directory as the file to be processed.  
```python txtr.py decode --model PATH/TO/TOKENIZER.MODEL < PATH/TO/FILE > PATH/TO/OUTPUTFILE```

Options:  
```
--upper: uppercase the first character in each sentence (line)
```

## Replace numbers
This step will try to replace the <num> tokens from the translated file using a reference file. Each line will be analyzed in both the translation and the reference and if the ammount of numbers in the reference corresponds to the amount of <num> tokens in the translation, the <num> tokens will be replaces the the scanned numbers.

```python txtr.py PATH/TO/REFERENCE PATH/TO/TRANSLATION```

## Evaluate
Evaluate the quality of a translation using the [sacrebleu](https://github.com/mjpost/sacrebleu)  
```python txtr.py PATH/TO/REFERENCE PATH/TO/TRANSLATION```  

Options:  
```
-lc: compute BLEU score on lowercased texts
```


