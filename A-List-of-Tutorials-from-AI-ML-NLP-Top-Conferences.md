# A (Pretty Comprehensive) List of Tutorials from AI/ML/NLP Top Conferences
Here is a pretty comprehensive list of all tutorials from AI/ML/NLP top conferences (see the end of the page), from 2010 to 2019, including 
* ICML, ACL, NAACL, EMNLP, AAAI, IJCAI and sometimes SIGIR. 

The tutorials are organized by the year. In each year, I further categorize all tutorials into the following types (disclaimer: the categorization is not perfect, because sometimes it is hard to determine which category a tutorial belongs to.): 
* research heuristics (some general information that is useful to everybody's research) 
* meta (optimization techniques, evaluation techniques, etc)
* concept/method in general (learning paradigms that are highly transferable and are very likely to be useful to many topics)
* real-word/specific problem (studies the nature of a particular/particular type of problem)
* techniques on problems (apply a specific method to a problem). 

## View the raw list:
View the list by right-click -> open image in new tab:
![](https://github.com/clulab/clulab/blob/master/attachment/top_conference_tutorials.png?raw=true)

## Topics in NLP
The categorization of the raw list above is very coarse, and might not be very informative. Therefore I attach a second list that has the relationship of the NLP topics. According to multiple references (e.g., [this lecture note](https://www.cs.jhu.edu/~jason/465/PDFSlides/lect35-future.pdf) and [this book](http://aima.cs.berkeley.edu/)), the three fundamental questions of computational linguistics are: formalism (how to represent knowledge), efficient computing (how to make use of the knowledge) and learning. I also include the sub-fields of NLP in this fine grained categorization. These sub-fields are collected from: top conference tracks, wikipedia ([1](https://en.wikipedia.org/wiki/Natural_language_processing), [2](https://en.wikipedia.org/wiki/Outline_of_natural_language_processing)) and some online discussion (View the list by right-click -> open image in new tab). 
![](https://github.com/clulab/clulab/blob/master/attachment/relationship_of_NLP_topics.png?raw=true)

## Tutorials clustered by fine-grained categorization
I reorganized the tutorials by the fine-grained categorization. Note that:
* I mainly concentrate on the fundamental aspects of NLP/ML (formalism, efficient computing and learning).There are many application fields (apply AI to a particular field, such as AI + health care, AI + traffic management) that I do not list in the graph.
* There are many fancy learning concepts, such as Bayesian learning, variational learning, spectral learning, metric learning, reinforcement learning. It is either that I do not know them well, or I am not sure they are helpful to my problems, so that I did not list them comprehensively. 
* Some topics that I think I may not work on in the near future (sigh) such as sentiment analysis, etc, are not included. 

View the list by right-click -> open image in new tab:
![](https://github.com/clulab/clulab/blob/master/attachment/tutorials_clustered_by_topics.png?raw=true)

## Why I list the tutorials
As far as I observe, the tutorials are usually
* not hard to understand
* interesting to many people in general
* pretty comprehensive w.r.t. the topic of the tutorial. 

Therefore, I think these tutorials are very good in that:
* they are very good materials to learn how the research interests change, so that we can learn some general laws.
* they are very good materials to learn what the latest hot-spots are. Usually hot-spot means there are many unsolved problems.  
* they are very good materials to learn the evolution of a particular research topic, so that we can better understand  what has been solved and what has not been. 
* they cover a wide variety of topics, and many are generally interesting. Keeping those topics in mind is helpful because sometime when we encounter a problem we may be able to find an answer in those topics. 

## Some research tips that I think are generally useful to every PhD:
(disclaimer: there might be other tutorials that I did not notice)
* ICML 2012: performance evaluation of learning algorithms: techniques, applications and issues
* AAAI 2015: how to be a PhD student
* EMNLP 2018: conducting laboratory experiments properly with statistical tools: an easy hands-on tutorial
* AAAI 2019: presenting a paper
* IJCAI 2019: what I talk about when I talk about reproducibility: a tutorial 

## Some works that I think are generally interesting to AI/ML/NLP guys:
(disclaimer: there might be other tutorials that I did not notice)
* NAACL 2012: 100 things you always wanted to know about linguistics but were afraid to ask
* ICML 2013: deep learning
* NAACL 2013: deep learning for NLP (without magic)
* AAAI 2013: deep learning of representations
* EMNLP 2016: practical neural networks for modeling for data analytics
* ICML 2016: stochastic gradient methods for larges-scale machine learning
* NAACL 2016: recent progress in deep learning for NLP
* ACL 2016: semantic representations of word senses and concepts
* IJCAI 2016: deep learning and continuous representations for NLP
* EMNLP 2018: writing code for NLP research
* ICML 2018: towards theoretical understanding of deep learning
* AAAI 2019: neural vector representations beyond words: sentence and document embeddings
* ICML 2019: a tutorial on attention in deep learning
 
## Tutorials about particular topics:
(disclaimer: there might be other tutorials that I did not notice about each topic)
* Generative model
    + IJCAI 2018: deep generative models
    + NAACL 2018: deep learning approach to text production
    + ACL 2019: storytelling from structured data and knowledge graphs: an NLG perspective
* Fake news detection
    + AAAI 2018: computational solutions against fake news: AI vs DB perspectives
    + AAAI 2019: adversarial machine learning
    + NAACL 2019: deep adversarial learning for NLP
* Active learning/interactive learning/lifelong learning
    + EMNLP 2016: lifelong machine learning for natural language processing
    + AAAI 2017/IJCAI 2017: interactive machine learning: from classifiers to robotics
    + ICML 2019: active learning from theory to practice
* Multi-modal NLP
    + NAACL 2016: multi-lingual multi-modal language processing using neural networks
    + ACL 2016: multi-modal learning and reasoning
    + ACL 2017: multi-modal machine learning
    + ACL 2018: connecting language and vision to actions
* Conversational AI
    + ACL 2017: deep learning for dialogue systems
    + ACL 2018: neural approached to conversational AI
    + NAACL 2018: deep learning for conversational AI
    + EMNLP 2018: deep chit-chat: deep learning for chatbots
    + EMNLP 2019: data collection and end-to-end learning for conversational AI
* Graph-based methods
    + IJCAI 2016: scalable learning of graphical models
    + EMNLP 2017: graph-based text representations: boosting text mining, NLP and information retrieval with graphs
    + EMNLP 2018: graph formalisms for meaning representations
    + ACL 2019: graph-based meaning representation: design and processing
    + AAAI 2019: graph representation learning
* Interpretable ML
    + IJCAI 2018: towards interpretable deep learning via fuzzy logic
    + AAAI 2019: on explainable AI: from theory to motivation, applications and limitations
* Natural language understanding:
    + ICML 2015: natural language understanding: foundations and state-of-the-art
    + IJCAI 2015: the evolution of natural language understanding and prediction technologies: from formal grammars to large scale machine learning


## Contribute to maintaining the list:
The tutorials are listed and presented by a mind map (drawn in the software "xmind"). I upload both a PNG image and the raw xmind file on the page. If anyone wants to modify this file, please download the xmind file and open it in the xmind software and modify it (both files are in the clulab/clulab/attachment/ folder).

