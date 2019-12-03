# Project Ideas

An unordered (?) list of projects that can be worked on, ideally with a "point of contact"...

## Research-Oriented

- **cross-sentence causal relation extraction** (Becky/Fan): Many causal relations expressed in text are *not* contained within a single sentence.  Further, the causal connection is not often explicity marked (i.e., ... As a result, ...).  This project is aimed at finding cross-sentence causal relations, where the cause and effect are in different sentences.  Ideally, the project will make use of the capabilities of Eidos, and potentially previous work on causal embeddings.
    - odin cross-sentence mentions with embedding constraints
    - train the embeddings on extracted pairs from Eidos

- **causal relations in personal stories** (Becky): Extracting causal relations in household stories of experiences with food insecurity, interventions, etc.  These can then be aligned with the graphs of causal relations (CAGs) extracted from larger document collections (e.g., UN reports, etc.).  There is an interesting story here -- the overlap (or lack thereof) between what impacts people at a personal level and what the international aid organizations are doing/reporting.  
    - Use case with data from Ethiopia
    - Mihai mentioned that there is a lot of implicit causality here, interesting by itself...


- **API to analyze the grounding/data coverage** (Marco/Becky): How well does a given ontology cover a given corpus?  What is missing?  What is poorly handled? How can this be visualized?  (Related to taxonomy acquisition)
    - input: ontology and extractions
    - output: stats

- **Entity boundaries** (Becky): Train something like BERT to know which conjunctions to split entities on and which not to... shouldn't need much data, right? It's just a binary classification...

## Software-Oriented

- **something about Fat Dynet?** (Mihai/Keith)

