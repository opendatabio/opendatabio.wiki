![Auxiliary model](https://raw.githubusercontent.com/opendatabio/datamodel/master/aux.png)

A **Person** entry represents one person which may or may not be directly involved with the database. It is used to store information about plant and voucher collectors, specialists, and database users. When registering a new person, the system suggests the name abbreviation, but the user is free to change it to better adapt it to the usual abbreviation used by each person. The abbreviation should be unique for one Person. *Data access:* [[full users|Interface-and-data-access]] may register new persons, and edit person details and remove person records that have no associated data.

The Person_Taxon table represents [[taxonomic|Taxon]] groups for which a person is a specialist. The Herbarium foreign key is used to list to which herbarium a person is associated.

The **BibReference** table should contain only the bibtex reference, formated as text. The BibtexKey, authors and other relevant fields are extracted from it. The Bibtexkey should be unique in the database, and a helper function is be provided to standardize it, with format <von? last name> <year> <first word of title>. The "von part" of the name is the "von", "di", "de la",  which are part of the last name for the authors. The first word of the title ignores common stop-words, such as "a", "the", or "in".

The importation and update of BibReferences perform checks to ensure that each entry is valid, but the accessor methods return "Invalid" in case a corrupted entry is already stored in the database. Currently, this may happen if the first author name has an escape sequence (such as \'e; see issue #11).

The **Herbarium** object stores basic information about a herbarium, plus the identification code for this herbarium in the Index Herbariorum (http://sweetgum.nybg.org/science/ih/). *Data access:* only [[SuperAdmins|Interface-and-data-access]] can register or remove herbaria.

**Images** are similar to Trait measurements in that they might be associated with all types of objects. It is possible to organize them in tags, such as "leaves" or "seeds" to indicate what are depicted in the image. It is still an open question whether the images will be stored as binary data inside the database, or in the server storage. Some sample tags should be provided on the database seed. TO-DO: the system should allow for more than one person responsible for each Image.
