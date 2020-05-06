# Building the LM

Note: minimally, this LM is a wrapper for GloVe embeddings. But it can be pretrained for next word prediction, so it becomes contextualized embeddings. First, edit this config file:

https://github.com/clulab/processors/blob/master/main/src/main/resources/rnnlm-en.conf

Importantly, make sure that `mandatoryWords` contains the list of words in your training dataset(s) (not testing!) and their frequencies.

You might also tune these values: `charEmbeddingSize`, `charRnnStateSize`, `wordRnnStateSize`.

Currently, `doTrain` is set to `false`, which means it is not doing any pretraining. I recommend letting it be `false`. I haven't seen major improvements from this, and this process takes days.

Also, importantly, the param `model` indicates the model fine name.

Once this is set, build your own LM with the command:

`sbt 'runMain org.clulab.lm.RnnLMTrain'`

This should take 3 - 4 minutes (without pretraining). The output is two files: `rnnlm.rnn` and `rnnlm.x2i` (the prefix of these files is whatever you set `model` to). The former file contains the DyNet parameters. The latter contains the vicabularies.

# Training/testing LstmCrfMtl

Similarly, to train the LstmCrfMtl you have to edit this config file (for NER):

`./main/src/main/resources/mtl-en-ner.conf`

Make sure you set `lm` to the name of the LM model you trained previously.

Then set `train`, `dev`, `test` to the values from your own dataset. The format is one word per line, and two columns per word, where the second column is the BIO label to be learned. For example:

```
The     O
European        B-ORG
Commission      I-ORG
said    O
on      O
...
```




