![Taxon model](https://raw.githubusercontent.com/opendatabio/datamodel/master/taxon.png)

The general idea behind the taxon model is that is should present tools for easily incorporating valid taxonomic names, with spell checking and added metadata, but allowing for the inclusion of names that are not considered valid (because they are still unpublished, are rare and thus not found in online databases, or because the user disagrees with the validity status of the databases).

In the **Taxon** table, the column "level" represents the taxonomic level (such as order, genera, etc). It is standardized following the [[general rules|http://www.iapt-taxon.org/nomen/main.php?page=art3]] by the International Association for Plant Taxonomy, considering Kingdom, Phylum, Class, Order, Family, Tribe, Genus, Species, Variety and Form with added levels for Sub- and Super- divisions of each - altough Super- divisions are not widely used in botany, they may be useful for registering other taxa, such as pollinators or herbivores. The column "parent_id" indicates the parent of this taxon, which may be several levels above it. The parent level should be strictly higher than the taxon level. It is possible to register a taxon without parents (such as a new genus that is still not classified), but this should be extremely rare. Other divisions, such as sections, series, infraorders or parvclasses, are not directly supported.

The names of the taxonomic levels are translated in the resources/lang/ directory.

It is also possible to register a taxon with the "clade" level, which is not taxonomic. It may represent a set of subspecies, infraspecies, categories, varieties, or morphospecies, or it may represent any larger clade. It is possible to register a clade inside a clade, up to a maximum nesting.

In the case that an intermediate level is registered, the system should check and allow the user to register the relevant children. (TODO: remove)

The name field of the taxon should contain only the specific part of name (in case of species, the epithet), but the insertion and display of taxons should be done with the full combination name.

When introducing a new taxon, there should be options to check its validity, spelling, and authorship in open databases (IPNI, ITIS, MOBOT, etc). It should be possible to enter an invalid name, or a name not checked in the bank, but it should be registered in the "valid" column. The Taxon_External table stores references to the relevant external databases, such as id. number of this taxon in the MOBOT database.

It is possible to include synonym data in the taxonomic table. To do so, one must fill in the "senior" relationship. If the senior field is left blank, it is understood that this taxon is the senior synonym. Junior synonyms should not be flagged as "valid".

The authorship of the taxon is usually given in the text field "author", when it is taken from the literature. In case the taxon is a morphotype, the author is instead the [[Person|Auxiliary Objects]] responsible for the identification, and the "author_id" column should be used instead. Either author or author_id may be null, but not both.

There are two distinct columns to help identify the publication (usually a research article) in which the taxon was described. It may be a [[bibliographic reference|Auxiliary Objects]] (in which case, use "bibreference_id") or a descriptive text (use the "bibreference" column). Both fields may be null, and both fields may be present for the same taxon.

The database seeds should include a basic classification of plants.

The Person_Taxon table represents taxonomic groups for which a [[Person|Auxiliary Objects]] is a specialist.

*Data access:* [[Full users|Interface-and-data-access]] are able to register new taxons and edit existing records. It is impossible to remove a taxon from the database.