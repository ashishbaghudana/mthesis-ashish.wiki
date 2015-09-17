## Documents for Annotation
* We annotate PubMed articles (abstracts & PubMed Central full-text articles):
    * Number of Abstracts: 100
    * PubMed articles are randomly sampled from the JNLPBA corpus. These have already been annotated with entity labels from the 5 classes - Protein, DNA, RNA, Cell Line and Cell Type.
      * The corpus was formed by filtering MEDLINE entries using the MeSH terms 'human', 'blood cells' and 'transcription factors'.
      * 2,000 abstracts were manually annotated for 36 terminal classes, which were then simplified to the 5 mentioned above, for the BioNLP/NLPBA 2004 task.
      * The publication year for all the training documents is within 1990-99.  
      * More information about the JNLPBA corpus is available [here](http://www.nactem.ac.uk/tsujii/GENIA/ERtask/report.html)

# Annotation Information

The entity classes follow JNLPBA corpus guidelines, with the 5 classes - Protein, DNA, RNA, Cell Type and Cell Line. We make use of only 3 out of the 5 classes:
    * `Proteins`
    * `DNA`
    * `RNA`

We annotate the relations:
    * `Proteins` <--> `DNA`
    * `Proteins` <--> `RNA`

## Annotation Rules

### Entity Classes: Protein, DNA, RNA

* **Annotation Format**: The JNLPBA corpus is tagged in the BIO format - beginning, inside and outside. One entity consists of the phrase originating from `B-`to `O` - no more, no less. Even if the tag contains articles such as `a, an, the`, conjunctions such as `of, for, and`, open parenthesis, closed parenthesis or commas, if its tag is not `O`, it automatically is (a part of) an entity.

* **Entity ranges**: The BIO format defines entity ranges specifically with `B` as the starting of the entity, `I` as the continuation of that entity and the first `O` as the end of the entity. e.g. `The/O katX/B-DNA gene/I-DNA of/O Bacillus/O subtilis/O`. The entity here is _katX gene_, which is of the class DNA.

* **Rule of acronyms**: If the acronym is part of the entity (as given by the rules above), it will be included in the entity name. eg. `Anti-Ro/B-protein (/I-protein SSA/I-protein )/I-protein autoantibodies/I-protein`. `(SSA)` will be part of the entity.

* **Entity Length**: An entity has to be of a minimum length 1 and can be arbitrarily long.

* **One Structure, Multiple Entities**: The JNLPBA corpus acknowledges that there may be multiple entities within one structure. However, for our purposes, one structure counts as one entity. eg. `sigmaB/B-protein and/I-protein sigmaF/I-protein` counts as one entity, even though _sigmaB_ and _sigmaF_ are different proteins.

* **Divided Mentions**: In certain cases, the same entity is divided into two fragments by a token. In such cases, the two will count as separate entities. eg. `T/B-protein cell/I-protein receptors/I-protein (/O TCRs/B-protein )/O`. _T cell receptors_ and _TCRs_ will both be separate entities.

* **Different Mentions**: In certain other cases, the first entity might be complete and the others might be qualified by the first. As long as they the entities are encapsulated in separate structures, they qualify as separate entities. eg. `SPOC/B-protein domain/I-protein RNA/I-protein binding/I-protein proteins/I-protein Rbm15/B-protein and/O Spen/B-protein and/O Wtap/B-protein`. The proteins mentioned in this sentence would be _SPOC domain RNA binding proteins_, _Rbm15_, _Spen_, and	_Wtap_.