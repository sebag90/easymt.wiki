# what is texter

## Split
Preprocess a TSV separated file containing aligned sentences in 2 languages. The Script will produce one file for each language. The files will be automatically saved in the same directory and will have the same name as the original file, but will be end in  ```.l1``` and ```.l2```.

```python easymt.py split PATH/TO/FILE```

## Clean
This step will remove xml tags from the corpus and apply some cleaning steps:
* enforce minimun and maximum length
* enforce a length ratio between the source and target sentence

This sped was inspired by the [cleaning script from the moses project](https://github.com/moses-smt/mosesdecoder/blob/master/scripts/training/clean-corpus-n.perl). 

```python easymt.py clean PATH/TO/FILE1 PATH/TO/FILE2 --ratio N, --max-len N --min-len N```

```
--ratio N: maximum length difference between target and source sentence (Default:9)
--max-len N: maximum length for any sentence (source or target - Default: 70)
--min-len: minimum length for any sentence (source or target - Default: 1)
```

## Chunk
This function is useful for language modeling. It takes a text file as input and chunks each line into sentences with N tokens.
If a sentence already has less than N tokens, nothing will happen.

```python easymt.py chunk PATH/TO/FILE1 PATH/TO/FILE2 --max-len N```

```
--max-len: maximum length of each sentence (Default: 256)
```

## Preprocess
This step will prepare text files to be used as input for easymt.
There are 2 mutually exclusive options:
* [Sentencepiece](https://github.com/google/sentencepiece): this option will use Google's sentencepiece library to preprocess the text files.
* [Sacremoses](https://github.com/alvations/sacremoses) and [subword splitting](https://github.com/rsennrich/subword-nmt)  
  Preprocess a data set by:  
  * normalizing punctuation
  * tokenizing the text
  * truecasing
  * applying subword encoding (optional)

```python easymt.py clean PATH/TO/FILE1 --language LANG```
Options:
```
--bpe N: number of subword splittings
--max-lines N: maximum number of lines used to train the preprocessing models (sentencepiece, truecaser, subword splitter)
--SP N: vocabulary size for the sentencepiece model (this option will process the text file using google's sentencepiece)
--replace-nums: number will be replaces by the <num> token
```

## split data set

## normalize

## replace numbers

## evaluate