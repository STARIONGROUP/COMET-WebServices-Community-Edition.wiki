## Databases

The CDP4-COMET server stores all its data in a [[PostgreSQL|https://www.postgresql.org/]] cluster. It uses 3 databases in that cluster. Their names are set in the `Backtier` section of the [[Configuration]]; the default names are used below.

| Database | Setting | Default name |
| -------- | ------- | ------------ |
| the server database | `Backtier:Database` | `cdp4server` |
| the restore database | `Backtier:DatabaseRestore` | `cdp4serverrestore` |
| the manage database | `Backtier:DatabaseManage` | `cdp4manage` |

### cdp4server

  - The database that contains all the data of a CDP4-COMET server: the site data, the model data and the reference data.
  - The data is divided over schemas, see [[Schemas]].

### cdp4serverrestore

  - A copy of the `cdp4server` database, made right after the server has been seeded with an Annex C.3 file. A server is seeded with `curl --form file=@"Data.zip" http(s)://<hostname>/Data/Exchange`, when `Backtier:IsDbSeedEnabled` is `true`.
  - The `cdp4server` database can be put back in the state it had right after the seed with `GET http(s)://<hostname>/Data/Restore`, when `Backtier:IsDbRestoreEnabled` is `true`. The server then drops the `cdp4server` database and creates it again as a copy of `cdp4serverrestore`.
  - Seed and restore are meant for development and testing, see [[Seed and Restore|ICD#seed-and-restore]] and the [[Integration Test Suite]]. Without a seed there is no `cdp4serverrestore` database.

### cdp4manage

  - An empty database that must exist before the server is seeded. It is the template from which the `cdp4server` database is created.
  - The server connects to it to drop and create the other two databases, because a database cannot be dropped while it is connected to.

## PostgreSQL

The CDP4-COMET Datastore is built using the [[PostgreSQL|https://www.postgresql.org]] relational database. PostgreSQL is a powerful, open source object-relational database system. It has more than 15 years of active development and a proven architecture that has earned it a strong reputation for reliability, data integrity, and correctness. It runs on all major operating systems, including Linux, UNIX (AIX, BSD, HP-UX, macOS, Solaris), and Windows. It is fully ACID compliant, has full support for foreign keys, joins, views, triggers, and stored procedures (in multiple languages). It includes most SQL:2008 data types, including INTEGER, NUMERIC, BOOLEAN, CHAR, VARCHAR, DATE, INTERVAL, and TIMESTAMP.

> CDP4-COMET is supported on PostgreSQL version 9.6 and above. The prefered major version of PostgreSQL is version 16.

An enterprise class database, PostgreSQL boasts sophisticated features such as Multi-Version Concurrency Control (MVCC), point in time recovery, tablespaces, asynchronous replication, nested transactions (savepoints), online/hot backups, a sophisticated query planner/optimizer, and write ahead logging for fault tolerance. It supports international character sets, multibyte character encodings, Unicode, and it is locale-aware for sorting, case-sensitivity, and formatting. It is highly scalable both in the sheer quantity of data it can manage and in the number of concurrent users it can accommodate. There are active PostgreSQL instances in production environments that manage many terabytes of data, as well as clusters managing petabytes. Some general PostgreSQL limits are included in the table below:

| Limit | Value |
| - | - |
| Maximum Database Size | Unlimited |
| Maximum Table Size | 32 TB |
| Maximum Row Size | 1.6 TB |
| Maximum Field Size | 1 GB |
| Maximum Rows per Table | Unlimited |
| Maximum Columns per Table | 250 - 1600 depending on column types |
| Maximum Indexes per Table | Unlimited |

> These details have been taken from the [[PostgreSQL About page|https://www.postgresql.org/about/]]. The many enterprise level features and virtually unlimited storage capability have led Starion to select this RDBMS as datastore for CDP4-COMET. Starion has relied on PostgreSQL for many years, the CDP3 relied on PostgreSQL as well.

## Design principles

The database structure is not written by hand. It is generated from the ECSS-E-TM-10-25 data model, just like the `Dao` classes of the [[CDP4-ORM]] that read and write it. The same rules are applied to every class of the data model, so when you know the rules you know the tables of any class. The rules are explained below with `ElementDefinition` as example. The kinds of tables are described in more detail on the [[Tables]] page.

### Inheritance

Every class of the data model has its own table, also the abstract classes. A class that derives from another class shares its `Iid` with it: the `Iid` of the table of the subclass is a foreign key to the `Iid` of the table of the superclass.

`ElementDefinition` derives from `ElementBase`, which derives from `DefinedThing`, which derives from `Thing`. One element definition is therefore stored as 4 rows with the same `Iid`, one in each of the tables `Thing`, `DefinedThing`, `ElementBase` and `ElementDefinition`. To read an element definition, these tables are joined on `Iid`.

A property is stored in the table of the class that declares it. The `Owner` of an element definition is declared by `ElementBase`, so the `Owner` column is found in the `ElementBase` table and not in the `ElementDefinition` table.

### Value properties - HSTORE

A property that holds a value, such as a text, a number, a boolean, a date or an enumeration, does not get a column of its own. All value properties that a class declares are stored together in one column, the `ValueTypeDictionary`. This column is of the PostgreSQL type [[hstore|https://www.postgresql.org/docs/current/hstore.html]]: a set of key-value pairs, with the name of the property as key and the value as text.

```
"Name" => "Battery", "ShortName" => "BAT"
```

Every table of the inheritance chain has its own `ValueTypeDictionary`. When a thing is read, the dictionaries of the chain are joined to one: `"Thing"."ValueTypeDictionary" || "DefinedThing"."ValueTypeDictionary" || ...`.

A property that refers to one other thing is not stored in the `ValueTypeDictionary`. It gets a column of type `uuid` with a foreign key to the table of the thing it refers to, such as the `Owner` column of `ElementBase`.

### One-to-many

A thing that is contained by another thing has a `Container` column, with a foreign key to the table of the container. The `Parameter` table has a `Container` column that refers to the `Iid` of the `ElementDefinition` table. The container itself does not store which things it contains.

The foreign key is created with `ON DELETE CASCADE`: when a container is deleted, the database deletes everything it contains.

When the contained things are ordered, the table of the contained thing also has a `Sequence` column that holds the position. An `Option` has a `Sequence`, because the options of an iteration are ordered.

### Many-to-many

A property that refers to more than one thing, without containing them, is stored in a table of its own: a cross table with the name `[Class]_[Property]`. The categories of an element definition are stored in the table `ElementBase_Category`, with the columns `ElementBase` and `Category`. Both columns are foreign keys and together they are the primary key.

When the references are ordered, the cross table also has a `Sequence` column, as in `FileRevision_FileType`.

A cross table can refer to a table in another schema. `ElementBase_Category` is found in the `Iteration` schema, and refers to the `Category` table in the `SiteDirectory` schema. See [[Schemas]].

### Transaction safe

Everything a request changes is written in one database transaction. When something fails, the transaction is rolled back and nothing has changed.

  - At the start of a transaction the server creates the temporary table `transaction_info`, which only exists for that transaction (`ON COMMIT DROP`). It holds the user, the time of the transaction and the moment in time that is read. The triggers and functions of the database read from it, see [[Triggers]] and [[Functions]].
  - All rows that are written in one transaction get the same time in `ValidFrom` and the same revision number. The revision number is handed out per `SiteDirectory` and per `EngineeringModel`.
  - All foreign keys are `DEFERRABLE`. Where things are written in an order in which they cannot refer to each other yet, such as when a model is created or a file is imported, the server sets the constraints to `DEFERRED`: the database then checks them when the transaction is committed.

### Caching tables

Reading a thing from the tables takes a join over the inheritance chain and over the cross tables. To avoid this, every concrete class has a `[Class]_Cache` table that holds the complete thing as JSON, in a `Jsonb` column, together with its `Iid` and `RevisionNumber`. The server writes this row when the thing is created or changed, and reads the things from the cache table when it reads the current data.

Next to the cache table, every concrete class has a `[Class]_Revision` table. It holds the same JSON, but one row for every revision of the thing instead of only the last one. It is used to return the history of a thing.

The cache and revision tables are copies. The data in the tables of the classes is the data that counts.

### Temporal data

The database keeps what the data was at an earlier moment in time.

  - Every table, also every cross table, has the columns `ValidFrom` and `ValidTo`. A row that is valid now has `ValidTo` set to `infinity`.
  - Every table has a `[Table]_Audit` table with the same columns, and an `Action` column that tells whether the row was inserted, updated or deleted. Triggers on the table write to the audit table when a row changes, and set the `ValidTo` of the row that is no longer valid.
  - To read the data of an earlier moment in time, the server selects the rows from the table and from its audit table that were valid at that moment: `"ValidFrom" < :instant AND "ValidTo" >= :instant`.

This is how the iterations of an engineering model are stored. There is one `Iteration` schema for all iterations of a model. An earlier iteration is not a copy of the data: it is the data of that schema, read at the moment in time at which the iteration ended.
