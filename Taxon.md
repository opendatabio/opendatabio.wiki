![Taxon model](https://raw.githubusercontent.com/opendatabio/opendatabio/master/datamodel/taxon.png)

The general idea behind the taxon model is that is should present tools for easily incorporating valid taxonomic names, with spell checking and added metadata, but allowing for the inclusion of names that are not considered valid (because they are still unpublished, are rare and thus not found in online databases, or because the user disagrees with the validity status of the databases).

In the **Taxon** table, the column "level" represents the taxonomic level (such as order, genera, etc). It should be standardized. The column "parent_id" indicates the parent of this taxon, which may be several levels above it. Check: the parent level should be strictly higher. One special node is the "root" of the taxonomic tree.

The only exception is the "clade" level, which is not taxonomic. It may represent subspecies, infraspecies, categories, varieties, or morphospecies (which is selected in column "category_id"), or it may represent any larger clade. The parent level checking must be done to ensure that the parent of each valid child of a clade has a strictly higher level.

In the case that an intermediate level is registered, the system should check and allow the user to register the relevant children. (TODO: clarify)

The name of the taxon should contain only the specific part of name (in case of species, the epithet). There should be a helper to "assemble" the full name from the epithet and its generum name.

When introducing a new taxon, there should be options to check its validity, spelling, and authorship in open databases (IPNI, ITIS, MOBOT, etc). It should be possible to enter an invalid name, or a name not checked in the bank, but it should be registered in the "valid" column, and the "validreference" column should contain a reference to the validator entity (link in IPNI, ITIS, etc?)

It is possible to include synonym data in the taxonomic table. To do so, one must fill in the "senior" relationship. If the senior field is left blank, it is understood that this taxon is the senior synonym. Junior synonyms should not be flagged as "valid".

The authorship of the taxon is usually given in the text field "author", when it is taken from the literature. In case the taxon is a morphotype, the author is instead the [[Person|Auxiliary Objects]] responsible for the identification, and the "author_id" column should be used instead. Either author or author_id may be null, but not both.

There are two distinct columns to help identify the publication (usually a research article) in which the taxon was described. It may be a [[bibliographic reference|Auxiliary Objects]] (in which case, use "bibreference_id") or a descriptive text (use the "bibreference" column). Both fields may be null, and both fields may be present for the same taxon.

The database seeds should include a basic classification of plants.

The Person_Taxon table represents taxonomic groups for which a [[Person|Auxiliary Objects]] is a specialist.

TODO: level should be a FK to a detailed table? Maybe taxonomic_category?? Should that table be Translatable? 
TODO: is it necessary to specify the "type" of clade (infrasp, subsp, etc)? Should all children of a clade be of the same level? (ATTENTION)