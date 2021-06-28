## Tables

### Thing
Every schema contains a Thing table, where all the currently active Things can be found.
Currently active in this case means that Things are (still) present in the current state of the 10-25 model.
A Thing that is removed from the 10-25 model can still be found in the database, but cannot be found in the Thing table anymore.

The Thing table contains the latest basic information about a Thing: 
- Iid
- ClassKind
- Current Revision number
- Last modification date/time
- Validity period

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

### Audit
The idea is that every change to a Thing is written to an Audit table.
Naming convention is `ThingName_Audit`, so ElementDefinition's Audit table name is `ElementDefinition_Audit`.

Audit tables get filled with data using several database triggers.
In the webservice, a setting is set to indicate that audit information needs to be written to the database.
This setting can be found in the temporary transaction_info table, that is created in the WebService code (Cdp4TransactionManager) when a transaction is created.

every table that supports the creation of audit records contains two database trigger for this purpose:
- [tableName]_audit_prepare
- [tableName]_audit_log

Both triggers refer to trigger functions located in the SiteDirectory schema.
- process_timetravel_before()
- process_timetravel_after()

Every INSERT statement creates a new audit record.
Every UPDATE statement creates a new audit record only if the audit_enabled setting in the transaction_info table is set to true.
Every UPDATE statement sets the validityEnd value of the most recently created existing audit record only if the audit_enabled setting in the transaction_info table is set to true.
Every DELETE statement creates a new audit record only if the audit_enabled setting in the transaction_info table is set to true.

Audit tables are used by the `ThingName_Data()` database functions. These tables retrieve data in the state it is/was at a specific moment in time.

Audit tables are defined for normal tables and also for cross tables.

### Cross table
Another table type is the Cross Table. 
A cross table defines a (weak) reference between two tables. 
For example the ReferencedElement property of an ElementDefinition is stored in the ElementDefinition_ReferencedElement table.

A cross table contains the following information:
- Iid of the first referenced table
- Iid of the second referenced table
- Validity period
- Custom data that belongs to the reference itself and not to one of the referenced tables.

### Revision
A revision table contains the state of 

### Cache