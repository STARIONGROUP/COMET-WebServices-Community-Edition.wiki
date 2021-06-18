## Tables

### Thing
Every schema has a Thing table, where all the currently active Things can be found.
Currently active in this case means that Things are present in the current state of the 10-25 model.
A Thing that is removed from the 10-25 model can still be found in the database, but cannot be found in the Thing table anymore.

The Thing table contains the latest basic information about a Thing: 
- Iid
- ClassKind
- Current Revision number
- Last modification date/time
- Valid period info

### Normal
A "normal" Table is a table that holds a Thing's specific data.
For example, an ElementDefinition's specific data is stored in the ElementDefinition table that resides in the Iteration_xyz schema.

A normal table contains more specific information about a Thing: 
- Iid
- Specific data stored in an hstore column named ValueTypeDirectory
- Container: A reference to the Thing's container Thing.
- Valid period info

As with the Thing table, these tables only contain currently active Things.
Currently active in this case means that Things are present in the current state of the 10-25 model.

### Audit
Audit tables are filled with data from the WebService, so from code, not database triggers.
The idea is that every change to a Thing is written to an Audit table.
Naming convention is `ThingName_Audit`

### Cross table

### Revision

### Cache