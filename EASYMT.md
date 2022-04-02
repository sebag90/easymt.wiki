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

## prepare batched dataset

## train model

## translate text