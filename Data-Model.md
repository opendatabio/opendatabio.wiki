This pages describe the data model for the database. The diagrams were made with MySQL Workbench, and are copied here for ease of reference. All models in the wiki should be up to date with the master branch; for the data model of previous versions see the MySQL Workbench included in the source code.

The models are divided into:

- [[Core Objects]]
- [[Auxiliary Objects]]
- [[Interface and data access]]
- Audit module: To be detailed. It is fundamental that the [[Identification]] table has full audit history, easily accessed.
- Temporary tables

# Programing directives and naming conventions

This software should adhere to Semantic Versioning, starting from version 0.1.0-alpha1. The companion R package should follow a similar versioning scheme.

All variables and functions should be named in English, with entities and fields related to the database being named in the singular form. All tables (where apropriate) should have an "id" column, and foreign keys should reference the base table with "_id" suffix, except in cases of self-joins (such as "taxon.parent_id") or foreign keys that reference a subclass of the Object class. The id of each table has type INT, except the Language table in which the id is the IETF language tag (such as en-US or pt-BR).