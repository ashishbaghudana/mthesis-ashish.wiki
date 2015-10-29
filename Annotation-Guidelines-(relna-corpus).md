## Documents for Annotation

* We annotate PubMed articles (abstracts only):
    * Number of Abstracts: 150
    * SwissProt is filtered for proteins from _Homo sapiens_ and having GO Term [GO:0003700](http://amigo.geneontology.org/amigo/term/GO:0003700) - transcription factor activity, sequence-specific DNA binding.
    * This gives 1145 proteins.
    * For each protein obtained from the step above, we obtain a list of publications that have cited this specific protein. From among the list publications, we further filter those papers that have been cited for __INTERACTION WITH ...__.
    * This forms our initial corpus without any entity recognition.
    * From our initial corpus of 1461 PMID abstracts, we filter 150 abstracts for entity recognition.
    * We run the list of 150 abstracts through [GNormPlus](http://www.ncbi.nlm.nih.gov/CBBresearch/Lu/Demo/tmTools/) Tagger, a named entity recognizer through its API.
      * By default, GNormPlus annotates entities of the type:
          * Gene (or Gene Product)
          * Gene Family
          * Protein Domain
          * Species
    * We ignore the categories Gene Family, Protein Domain and Species, and focus solely on Gene (or Gene Product).
    * Using normalized identifiers (NCBI Gene ID) for each gene or gene product (GGP), we cross-reference it with UniProt to obtain corresponding UniProt IDs, and further categorize the GGP into having transcription factor activity or not (based on the GO Term GO:0003700).
    * In the final step, the entities in PubTator format are converted into Anndoc format (for TagTog) for relationship annotation using the Python module [PubTator2Anndoc](https://pypi.python.org/pypi/PubTator2Anndoc/0.1.0).

# Annotation Information

The entity classes used in our classification system are:
* `Transcription factor GGP`
* `Transcription factor-binding GGP`

We annotate the relation:
* `Transcription Factor` <--> `Transcription factor-binding`

## Annotation Rules

### **Rostlab Annotations for TranscribText**

* **Entity Types**: We annotate entities of the type Transcription Factor and Transcription Factor-binding.

* **Normalization**: An entity is normalizable if it can be looked up in a standard database.
    * Entities must be searchable in NCBI Gene DB and must have a single unique Gene ID or equivalently, a unique Swissprot ID (UniProt contains un-reviewed proteins, that makes it difficult to normalize).

* **Entity Boundaries**: Often GNormPlus misrepresents boundaries. For example, an entity may be incorrectly tagged as `Estrogen receptor (ER`. This is corrected to `Estrogen receptor` and `ER` while reviewed tags.

* **Rule of acronyms**: Wherever the full name is annotated, also annotate the abbreviation / acronym. For instance, In `Androgen receptor (AR)`, `Androgen receptor` and `AR` are both annotated.

* **Unidentified Entities**: If an entity is recognized at one place, and not at the other, annotate all mentions of the entity.

### Relations
* We are looking for physical interactions between TF GGPs and TF-binding GGPs. This gives us two broad categories of relationships.
    * TF-binding proteins that regulate / modify / co-activate other transcription factors.
    * Genes that are transcribed by the transcription factor.

* **TODO** Is there a need for a coreference relationship? For instance, if an entity is referred to both in its expanded and abbreviated form.

#### _Meaningful Relation_ (definition)

* A relation is meaningful if either of following two conditions is true:
      1. We can find the written _words_ used by the author that implies that there can be a relation (in this case, the relation is not inferred):
        * Example: "The `katX gene` of Bacillus subtilis is under dual `control` of `sigmaB` and `sigmaF`".  In the given example, we have the _words_ that clearly suggests that `katX gene` is related to `sigmaB` and `sigmaF` under the `gene expression` GO ontology. We do not need to infer anything here.

      2. We can **infer** the relation from the context:
        * Example: "`IL-2 gene` expression and `NF-kappa B` activation through CD28 requires reactive oxygen production by `5-lipoxygenase`". Even though `5-lipoxygenase` does not directly cause transcription of `IL-2 gene`, the sentence implies that `IL-2 gene` expression _depends_ on `5-lipoxygenase`. This would be annotated under the GO ontology `gene expression`.

#### General rules for relations:

* _Always_ if you relate the long name (or abbreviation) , do relate the abbreviation (or, respectively, long name) as well .
* Names almost equal but still spelt slightly differently should be considered as "different entities" for annotation purposes. That is, when considering relations, you should relate both entities to whatever is needed.