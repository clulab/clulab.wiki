# What is this page for overall?
* This page has the topic-based literature reviews/learning notes.
* These literature reviews/learning notes are composed by the faculties/grad students.
* These reviews/notes are not necessarily super comprehensive, but should be generally interesting to CLU lab researchers. 

# What reviews/notes are accepted?
* New: Should (as much as possible) include the latest research (usually of the current year). This is because new research topics usually means a lot of open problems and low-hanging fruits. There are much more chances of publications of new research topics compared with old research topics. 
* General: The reviews/notes should be generally interesting to all researchers in the lab. Don't put very specific topics here (see the bulletin below for the examples). 
* Topic based: Don't include just one paper for each topic. Instead, try to add a few things about one topic (or at least a review paper), so that other researchers can do a little comparison between different works under that topic, and will have a more comprehensive view of the topic. 

# Examples of desirable and undesirable reviews/notes?
## Desirable reviews/notes
* Prompt tuning: pretty new problem, could potentially be used to a wide range of problems, like sentiment analysis, summarization, QA.
* Huggingfaces's `generate()` function explained, like [this](https://huggingface.co/blog/how-to-generate): pretty much everyone uses huggingface today, and Seq2seq models can be used to a lot of tasks. Knowing different ways of generating the sequences could be very helpful.  
## Undesirable reviews/notes
* A zero-shot learning method for named entity recognition in [Domain]: this topic is too specific, and has limited potential to be used by a lot of other researchers in the lab. 
* LSTM explained, like [this](https://colah.github.io/posts/2015-08-Understanding-LSTMs/): this is a very good review in 2015/2016, but now it is too dated. 

# Why do we need this page? 
* New research topics mean a lot of open questions (easier for publication).
* General topics means it can be applied to many different down-stream tasks. A lot of research works are done in this way: apply a method to a particular problem and show benefits. 

# Difference from reading group papers?
* I think the difference is very obvious now, so will just skip this :)


# How can I contribute?
* Write the notes: create your own notes in rmarkdown in [this directory](https://github.com/clulab/clulab/tree/master/HotResearchTopics). 
* Add the notes you wrote to this page, just like below. Please name it in the manner [year][space][topic].

# Lists of reviews/notes
* [2021 Prompt Engineering and Tuning](https://github.com/clulab/clulab/blob/master/HotResearchTopics/2021_PromptTuning.md)
* [2021 Data Augmentation in NLP (in progress)](https://github.com/clulab/clulab/blob/master/HotResearchTopics/2021_DataAugmentation.md)