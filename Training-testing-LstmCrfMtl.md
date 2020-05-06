# Building the LM

Note: minimally, this LM is a wrapper for GloVe embeddings. But it can be pretrained for next word prediction, so it becomes contextualized embeddings. First, edit this config file:

https://github.com/clulab/processors/blob/master/main/src/main/resources/rnnlm-en.conf

Importantly, make sure that `mandatoryWords` contains the list of words in your training dataset(s) (not testing!) and their frequencies.

