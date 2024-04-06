#### Identifying important citations, defined as a classification task with either two classes or four classes:
<img width="463" alt="image" src="https://github.com/yusuferdemnacar/sonar/assets/74511892/6954315d-aa83-4c47-ad76-4a25b464a81e">


* They annotate a dataset of approximately 450 citations with citation importance information.
* A supervised classification approach that separates important from incidental citations using a battery
of features, ranging from citation counts to where the citation appears in the body of the paper. 

### Key Aspects:
1. The more citations a paper receives in the body of the
citing work, the more important the citation is likely to
be.
2. It matters where the citation appears. For example, a citation in the Related Work section is likely to indicate an
incidental citation. On the other hand, a citation in the
Methods section indicates that the cited work is used or
extended in the citing paper, which signals importance.
3. Citations appear in many forms. Some are direct, i.e., the
citation follows an established proceedings format, or indirect, where the work is cited by mentioning the name
of an author, typically the first author, the name of the
cited algorithm, of a description of the algorithm. Table 3
shows examples of indirect citations. Thus, in order to reliably implement the first two observations, one has to first
identify both direct and indirect citations.

### Features:

Using both direct and indirect citations, we extract the following features from each citation tuple:

• (F1) Total number of direct citations: This feature
counts the total number of citations to the cited paper.

• (F2) Number of direct citations per section: Similar to
the above feature, but counts are qualified by the section
in which they appear. 

• (F3) Total number of indirect citations and number of
indirect citations per section: Similar to the previous
two features but focusing on indirect features. 

• (F4) Author overlap (Boolean): This feature is set to true
if the citing and the cited works share at least one common
author. The intuition behind this feature is that shared authors indicate that the new work is likely to be an extension of the cited paper.

• (F5) Is considered helpful (Boolean): This feature is set
to true if a sentence in which a citation occurs contains
phrases such as “we follow” or “we used”, which are hints
that the author of the citing work considers the cited paper
to be important.

• (F6) Citation appears in table or caption (Boolean): Set
to true if at least a citation appears in a table or a caption
of a figure or table. This is an indicator that the author of
the citing work is comparing her results to the cited paper.

• (F7) 1 / number of references: This feature computes the
inverse of the length of the citing paper’s reference list,
which hints to the value of receiving one citation, e.g., if it
is one citation from a total of two references, this citation
is clearly important.

• (F8) Number of paper citations / all citations: Similarly, this feature computes the number of direct citations
instances for the cited paper over all the direct citation
instances in the citing work.

• (F9) Similarity between abstracts: This feature computes the similarity between the cited and citing paper’s
abstracts using the cosine similarity of the tf-idf scores.
The intuition behind this feature is that the closer the abstracts, the more likely the new work extends the cited
paper.

• (F10) PageRank: This feature computes the PageRank
score (Page et al. 1999) of the cited paper, as a measure
of the cited work’s importance.

• (F11) Number of total citing papers after transitive
closure: This feature records the number of citing papers
after the transitive closure, e.g., papers that cite the cited
work, papers that cite those papers, etc.

• (F12) Field of the cited paper: This feature stores the
particular computer science subfield to which the cited
paper belongs. This is work in progress: we currently developed a classifier that identifies if a paper describes a
software system or not. This classifier was developed as
part of a scientific literature search engine and is based
on bag of words technique matching system names with
citation contexts.


#### Final Notes:
In future work, they will improve the extraction of the paper description and,
correspondingly, of the indirect citations, by implementing
tiling algorithms that merge incomplete descriptions. We
will continue to improve the features used to represent a citation. For example, we will explore different ways of normalizing citation counts, e.g., by dividing by the total number of references and/or citations in the citing paper. Also,
we will evaluate new features like the rhetorical function of
citations (Teufel, Siddharthan, and Tidhar 2006).
#### Related Work
There has been considerable effort in the past decade on
citation indexing systems (Giles, Bollacker, and Lawrence
1998; Lawrence, Giles, and Bollacker 1999; Councill, Lee,
and Giles 2006) and on algorithms that analyze these citation graphs to, e.g., understand the flow of research topics in the literature, model the influence of specific papers in their field, or recommend citations for a given
topic; see, inter alia, (Dietz, Bickel, and Scheffer 2007;
Gruber, Rosen-Zvi, and Weiss. 2008; Nallapati et al. 2008;
Daume III 2009; Sun et al. 2009; Wong et al. 2009; Nallapati, McFarland, and Manning 2011). However, by and large,
these works assume that all citations are important, which
we dispute in our work. We argue that by identifying the citations that are truly important, we will arrive at a better understanding of published research, which will lead to novel
or more accurate applications of scholarly big data.
Our work is closest to (Zhu et al. 2013), which focuses on
identifying key references for a given paper. Zhu et al. create
a dataset of citations, labeled according to their influence by
the authors of the citing papers, and train a supervised classifier with four features to predict academic influence. Our
work is different in that our dataset of citations is annotated
by (unbiased) domain experts