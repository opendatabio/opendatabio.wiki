TODO: Data model and diagram!

The **Census** and **Project** tables refer to grouping of objects or measurements. Each of them has a [[Person|Auxiliary Objects]] who is the project/census "owner", and may have one or more related Persons. The data pertaining to a Project or Census may have a privacy directive: public access; restricted access (only allowed Users may access it); free access after registering; free access after admin approval. These approvals will be stored in a **DataAccess** table. These objects need to be documented; it is currently unclear how clashing directives should be applied. A census or project may have an associated [[BibReference|Auxiliary Objects]] for citation. An object or measurement may be part of zero, one or more than one projects/censuses.

The **User** table stores information about the database users and administrators. It is connected with the **Role** table, which is in turn used to specify which operations are allowed in the **Access** table (ACL; not to be confused with the DataAccess, above). Each **User** is associated with a single [[Person|Auxiliary Objects]]. When a new user is registered on the database, she can either create a new Person, or associate herself with an existing Person. TODO: read https://laravel.com/docs/5.4/authorization - see issue #3.

The **Translation** table stores information to translate the interface to other languages. The **UserTranslation** translates user data, such as [[Trait]] names and categories, to other languages.

The **Site_Config** table is a key/value relation, with configurations pertaining to this installation. It can have as keys "title", "tag" (for the main page), "proxy url", "proxy port", "proxy user" and "proxy password".

There should be a structure to store which **Plugins** are installed on a given database and which are the compatible system versions.

A **Form** is an organized group of variables, defined by a User in order to create a custom form that can be filled in in the system. A Form consists of a group of ordered Traits, which can be marked as "mandatory". Related entities are the **Report** and the **Filter**.

The **Job** and **UserJob* tables are used to background tasks, such as importing and exporting data. Any user should be allowed to create a job; cancel their own jobs; list all past and active jobs; see the details of a finished job. The Job table contains the data used by the Laravel framework to interact with the Queue. The data from this table is deleted when the job runs successfully. The UserJob entity is used to keep this information, along with allowing for job logs, retrying failed jobs and cancelling jobs that have not yet finished.