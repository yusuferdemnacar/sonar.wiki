### Documentation of CORD-19 Citation Graph

CORD-19 is a corpus of academic papers about COVID-19 and related coronavirus research. It's curated and maintained by the Semantic Scholar team at the Allen Institute for AI to support text mining and NLP research. See the [paper](https://www.aclweb.org/anthology/2020.nlpcovid19-acl.1/).

Using the final release of CORD-19 (2022-06-02), we have created a dataset containing papers and authors. Node types are Paper and Author (CITES edge between papers and AUTHOR_OF edge between authors.)

CORD-19 Dataset contains 1M+ papers with various type of ids (semantic scholar id, DOI, pubmed id, pubmed central id, semantic scholar sha etc). However, there are various defects in the dataset:
* Duplicate papers (The same papers are included with different id types)
* Papers without ids. (Most of them are included with a valid in dataset, so they are also duplicate)
* Papers with old sha or semantic scholar id
* Invalid id

We have fetched the reference of papers. In this process, we see that there is problem with some ids. There can be different reasons behind these failures such as retracting paper, invalid entry in dataset etc.

After data processing we have finalized the dataset with following statistics:
* 728675 Papers
* 2210182 Authors
* 5875659 Citation Edges (CITES)
* 4396298 Authorship Edges (AUTHOR_OF)

Still there are some defects in the dataset due to data given by semantic scholar:
* 17160 citation cycle (2 papers cites each other) 


Further info for CORD-19 Dataset: https://github.com/allenai/cord19