![Interface model](https://raw.githubusercontent.com/opendatabio/datamodel/master/interface.png)

The **User** table stores information about the database users and administrators. Each **User** is associated with a default [[Person|Auxiliary Objects]]. When this user enters new data, this person is used preferentially as the data collector. 

The **Project** and **DataSet** tables refer to grouping of [[objects|Core Objects]] or [[Measurements|Traits]], respectively. Each of them has at least one **User** marked as administrator, who has total control over the project. Other users may have partial control over that data. The data pertaining to a Project or Census may have a privacy directive: public access; restricted access (only allowed Users may access it); free access after registering; free access after admin approval. These approvals will be stored in a **DataAccess** table. These objects need to be documented; it is currently unclear how clashing directives should be applied. A census or project may have an associated [[BibReference|Auxiliary Objects]] for citation. An object or measurement may be part of zero, one or more than one projects/censuses.

The **UserTranslation** translates user data, such as [[Trait]] names and categories, to other languages.

There should be a structure to store which **Plugins** are installed on a given database and which are the compatible system versions.

A **Form** is an organized group of variables, defined by a User in order to create a custom form that can be filled in in the system. A Form consists of a group of ordered Traits, which can be marked as "mandatory". Related entities are the **Report** and the **Filter**.

The **Job** and **UserJob** tables are used to background tasks, such as importing and exporting data. Any user should be allowed to create a job; cancel their own jobs; list all past and active jobs; see the details of a finished job. The Job table contains the data used by the Laravel framework to interact with the Queue. The data from this table is deleted when the job runs successfully. The UserJob entity is used to keep this information, along with allowing for job logs, retrying failed jobs and cancelling jobs that have not yet finished.