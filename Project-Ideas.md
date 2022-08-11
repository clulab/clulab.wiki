# Project Ideas

An unordered (?) list of projects that can be worked on, ideally with a "point of contact"...

## Research-Oriented

- **K-Map projects**: https://github.com/UA-KMAP/kmap-datasets-and-research-problems

- **Improvements to our NLP library**:
> - Rule-based NER implemented in Odin (for time, dates, and other regular entities) (Mihai/Steve).
> - Deterministic coreference resolution (Mihai).
> - Multi-lingual processors (Mihai).
> - Merging datasets for SRL: PropBank + OntoNotes (Mihai).

- **Compress word embeddings using an auto-encoder** (Marco/Keith/Mihai). See: https://aaai.org/ojs/index.php/AAAI/article/view/4692, web.stanford.edu/class/archive/cs/cs224n/cs224n.1184/reports/997.pdf, aclweb.org/anthology/W19-4328, arxiv.org/pdf/1906.05807.pdf

- **Cross-sentence causal relation extraction** (Becky/Andrew/Fan): Many causal relations expressed in text are *not* contained within a single sentence.  Further, the causal connection is not often explicitly marked (i.e., ... As a result, ...).  This project is aimed at finding cross-sentence causal relations, where the cause and effect are in different sentences.  Ideally, the project will make use of the capabilities of Eidos, and potentially previous work on causal embeddings.
    - odin cross-sentence mentions with embedding constraints
    - train the embeddings on extracted pairs from Eidos

- **Causal relations in personal stories** (Becky): Extracting causal relations in household stories of experiences with food insecurity, interventions, etc.  These can then be aligned with the graphs of causal relations (CAGs) extracted from larger document collections (e.g., UN reports, etc.).  There is an interesting story here -- the overlap (or lack thereof) between what impacts people at a personal level and what the international aid organizations are doing/reporting.  
    - Use case with data from Ethiopia
    - Mihai mentioned that there is a lot of implicit causality here, interesting by itself...


- **API to analyze the grounding/data coverage** (Marco/Becky): How well does a given ontology cover a given corpus?  What is missing?  What is poorly handled? How can this be visualized?  (Related to taxonomy acquisition)
    - input: ontology and extractions
    - output: stats

- **Entity boundaries** (Becky): Train something like BERT to know which conjunctions to split entities on and which not to... shouldn't need much data, right? It's just a binary classification...

- **Contextualized embeddings at different levels of abstraction** (Mihai): a generalization of FLAIR.

- **Analyze societal biases encoded in contextualized embedding** (Mihai).

- **Revisit DIRT using transformers** (Mihai).

- **Cross-domain embeddings** - revisit the cross-language embeddings but for multiple domains rather than different languages. Seems to be a harder problem (Becky/Marco/Mihai).

- **Temporal expression extraction** - implement a temporal NER using Odin.

- **Deterministic coreference resolution** - reimplement our CL paper in processors.

- **MTL with semantic tags in processors** - see: http://www.lrec-conf.org/proceedings/lrec2020/pdf/2020.lrec-1.382.pdf, https://arxiv.org/abs/1808.09716

## Software-Oriented

- **Compare Dynet and PyTorch on the JVM** (Mihai/Keith): this may lead to rewriting some of processors code to use Nexus (the PyTorch) Scala wrapper rather than our own fatdynet.

- ~~**Solve the Large Dependency Problem** (Keith): We need something to store large dependencies such as neural network
models, word to vector files, geolocation databases, etc. that interfaces well with the build system and versions well.
This may mean running our own maven-type server.~~

- ~~**Make sbt template** (Keith): Most of our projects start with the copying of some `build.sbt` file that was lying around.  It is probably outdated.  We could have a simple template starter project, but then it is difficult to know what values to replace for the new project and cloning one repo to turn into a different repo doesn't sound good.  There seems to be something built for the purpose and described at [https://www.scala-sbt.org/1.x/docs/sbt-new-and-Templates.html](https://www.scala-sbt.org/1.x/docs/sbt-new-and-Templates.html).  It would be great to just type `sbt new clulab/sbt-seed.g8` and maybe answer a few questions that fill in the right blanks.  I can imagine a specialization of this especially for resources to be published to artifactory.  We have a template now, but it is passive, and it's easy to overlook some of the values.~~
