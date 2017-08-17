![Identification model](https://raw.githubusercontent.com/opendatabio/datamodel/master/identification.png)

The **Identification** table represents the identification data for a [[Plant]] or Voucher. It includes several optional fields, but the person responsible for the identification and identification date should be mandatory when entering data manually (ie, except when importing batch). The identification may be given with modifiers such as "confer" (cf.) or "affinis" (aff.). The identification information may also include the herbarium identification number for the item to which the object was compared. 

The system will only accept as new identifications names that (1) are valid; (2) have level equal to or greater than species and (3) are leafs. This means that if a species has at least one subspecies or variety registered, the identification must be done on subspecies or varieties level. This also means that if a genus has no species registered, the user must register one as a morphotype (such as "Licaria sp1").

The database seed should include the relevant modifiers.