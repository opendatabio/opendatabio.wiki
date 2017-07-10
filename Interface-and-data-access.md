![Interface model](https://raw.githubusercontent.com/opendatabio/datamodel/master/interface.png)

The **User** table stores information about the database users and administrators. Each **User** is associated with a default [[Person|Auxiliary Objects]]. When this user enters new data, this person is used preferentially as the data collector. There are three possible **access levels** for a user: Registered User (the lowest level), Full User and SuperAdmin (the highest level). Generally, registered users have very few permissions, and superadmins have most permissions. Each user is assigned to the registered user level when she registers in the system. After that, a SuperAdmin may promote her to Full User or SuperAdmin. *Data access:* the list of registered users may be seen by Full Users or SuperAdmins. SuperAdmins also have the ability to edit other users and remove them from the database.

The **Project** and **DataSet** tables refer to grouping of [[objects|Core Objects]] or [[Measurements|Trait]], respectively. Each of them has at least one **User** marked as administrator, who has total control over the project, and can edit the project's name, webpage, [[citation keys|Auxiliary Objects]], etc. Project administrators may grant the following roles to other users: **administrator**, **collaborator** or **viewer**. Project collaborators, as well as administrators, are able to insert new objects into the project and edit these objects, but are not able to delete records or change the project's configuration. Only **Full Users** and **SuperAdmins** may be assigned as **administrators** or **collaborators** - this means that the system must also check the user access level before granting access. Project viewers are allowed only read-only access to the project's data. 

Also, the data pertaining to a **Project** or **DataSet** may have a privacy directive: public access; access restricted to registered Users; or restricted access to authorized Users. The default access is restricted to authorized Users. These approvals will be stored in a **Project_User** table (or **DataSet_User** table, for datasets). 

Each [[Plant]] and Voucher must be associated with a project. [[Taxons|Taxon]] may be associated with a project (eg, unpublished names and morphotypes). Every registered user is created along with a restricted Project which is referred to as her **user space**. This allows users to import plant and voucher data before incorporating them into a larger project. It is possible to export batches of objects from one project to another.

**DataSets** are groups of [[Measurements|Trait]], and have a similar authorization policy. Each DataSet may have one or more administrators, collaborators and viewers, and the administrator may set the privacy level to public access or restricted to registered users. In case the dataset and project directives clash, the most restrictive is applied.

DataSets must have some form of associated metadata (see eg. https://ppbio.inpa.gov.br/repositorio/dados), and may be related to Tags.

One last thing to notice: database **SuperAdmins** have access to all objects, regardless of project or dataset configuration.

These objects need to be documented; it is currently unclear how clashing directives should be applied. A census or project may have an associated [[BibReference|Auxiliary Objects]] for citation. An object or measurement may be part of zero, one or more than one projects/censuses.

A [[Taxon]] may be associated with a **Project**, if it refers to an unpublished taxon or a morphotype.

The **UserTranslation** translates user data, such as [[Trait]] names and categories, to other languages.

There should be a structure to store which **Plugins** are installed on a given database and which are the compatible system versions.

A **Form** is an organized group of variables, defined by a User in order to create a custom form that can be filled in in the system. A Form consists of a group of ordered Traits, which can be marked as "mandatory". Related entities are the **Report** and the **Filter**.

The **Job** and **UserJob** tables are used to background tasks, such as importing and exporting data. Any user should be allowed to create a job; cancel their own jobs; list all past and active jobs; see the details of a finished job. The Job table contains the data used by the Laravel framework to interact with the Queue. The data from this table is deleted when the job runs successfully. The UserJob entity is used to keep this information, along with allowing for job logs, retrying failed jobs and cancelling jobs that have not yet finished. *Data access:* each registered user can see, edit and remove their own UserJobs.