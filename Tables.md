## Tables

### Normal
A "normal" Table is a table that holds a Thing's specific data.
For example, an ElementDefinition's specific data is stored in the ElementDefinition table that resides in the Iteration_xyz schema.

A normal table contains more specific information about a Thing: 
- Iid
- Specific data stored in an hstore column named ValueTypeDirectory
- Container: A reference to the Thing's container Thing.
- Validity period

As with the Thing table(s), these tables only contain currently active Things.
Currently active in this case means that Things are still present in the current state of the 10-25 model.

### Generalization tables
ECSS-E-TM-10-25 uses Generalization. In Object Oriented Programming (OOP) this is called Inheritance.
A class can inherit its properties from another class. The other class is called a base class in OOP.
In ECSS-E-TM-10-25 this base class is called a Generalization.
There are specific tables for these Generalizations.
For example, ElementBase is defined as a Generalization for ElementDefinition.
In the Database a table for Elementbase and ElementDefinition can be found.
DefinedThing is a generalization of ElementBase, so that table can also be found in the database.
Thing is a generalization of DefinedThing, so that table can also be found in the database.

### Audit
The idea is that every change to a Thing is written to an Audit table.
Naming convention is `ThingName_Audit`, so ElementDefinition's Audit table name is `ElementDefinition_Audit`.
For all Normal, Generalization and cross tables an ???_Audit counterpart exists in the database.

Audit tables get filled with data using several database triggers.
In the webservice, a setting is set to indicate that audit information needs to be written to the database.
This setting can be found in the temporary transaction_info table, that is created in the WebService code (Cdp4TransactionManager) when a transaction is created. The transaction_info table is removed directly when the transaction is committed.

Every table that supports the creation of audit records contains two database triggers for this purpose:
- [tableName]_audit_prepare
- [tableName]_audit_log

Both triggers refer to trigger functions located in the SiteDirectory schema.
- process_timetravel_before()
- process_timetravel_after()

Every INSERT statement creates a new audit record.
Every UPDATE statement creates a new audit record only if the audit_enabled setting in the transaction_info table is set to true.
Every UPDATE statement sets the validity (column validTo) of the most recently created existing audit record only if the audit_enabled setting in the transaction_info table is set to true.
Every DELETE statement creates a new audit record only if the audit_enabled setting in the transaction_info table is set to true.

Audit tables are used by the `ThingName_Data()` database functions. These tables retrieve data in the state it is/was at a specific moment in time.

Audit tables are defined for normal tables but also for cross tables.

### Cross table
A cross table defines a (weak) reference between two tables. 
For example the ReferencedElement property of an ElementDefinition is stored in the ElementDefinition_ReferencedElement table.

A cross table contains the following information:
- Iid of the first referenced table
- Iid of the second referenced table
- Validity period
- Custom data that belongs to the reference itself and not to one of the referenced tables.

### Revision
A revision table contains the complete state of a Thing in a specific revision.
A revision number is a unique transaction number. Typically all updated/inserted rows in a single transaction share the same revision number.
The latest revision of all currently active Things can be found in the "normal" tables and of course in the [schemaname].Thing table.

A revision table contains the following information:
- Iid -> Unique identifier
- RevisionNumber -> The revision number of this specific version of the state of the Thing
- Instant -> the transaction time, retrieved by the `SiteDirectory.get_transaction_time()` Database Function
- Actor -> The Iid of the person that created the revision row
- Jsonb -> The state of the Thing as Json data

A revision row is created in the WebService using the RevisionService class.

### Cache