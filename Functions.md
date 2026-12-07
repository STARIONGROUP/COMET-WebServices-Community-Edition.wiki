## Functions

The CDP4-COMET database has a small number of functions, written in PL/pgSQL. Most of them are called by the [[Triggers]] and by the default values of columns, and not by the CDP4-COMET WebServices directly.

Many functions read from the `transaction_info` table. This is a temporary table that the WebServices create at the start of every transaction, and that PostgreSQL drops when the transaction ends. It has the columns `user_id`, `period_start`, `period_end`, `instant`, `transaction_time` and `audit_enabled`.

> Up to version 8 of the WebServices every table also had a `[ThingName]_Data()` function. These functions were removed in version 9.0.0, together with the views, see [[Views]].

### SiteDirectory

The functions in the `SiteDirectory` schema are used for all schemas, also for the `EngineeringModel` and `Iteration` schemas.

#### Functions that read from transaction_info

Each of these functions returns one value from `transaction_info`. When the table does not exist, for example when SQL is run by hand, the function returns the default.

| Function | Returns | Default |
| -------- | ------- | ------- |
| `get_session_user()` | `user_id`: the `Iid` of the person who makes the change | `NULL` |
| `get_transaction_time()` | `transaction_time`: the time of the transaction. All rows that are written in one transaction get this time | `statement_timestamp()` |
| `get_session_instant()` | the moment in time that is read: `instant`, or `period_end` when `instant` is later than `period_end` | `infinity` |
| `get_session_timeframe_start()` | `period_start`: the start of the period that is read | `-infinity` |
| `get_audit_enabled()` | `audit_enabled`: whether an update or a delete is written to the `_Audit` tables | `true` |

`get_transaction_time()` is the default value of the `ValidFrom` column of every table.

#### get_current_revision()

Returns the revision number of the `SiteDirectory` for the current transaction.

  - It looks in the `RevisionRegistry` table for a row with the time of the transaction. When there is one, it returns the revision number of that row. All changes of one transaction therefore get the same revision number.
  - When there is none, it takes the next number from the `Revision` sequence and adds a row to `RevisionRegistry`, with the revision number, the time of the transaction and the user.
  - It then sets the `LastModifiedOn` and the `RevisionNumber` of the `SiteDirectory` itself. This change is always written to the `_Audit` table, also when `audit_enabled` is `false`.

#### revision_management()

A trigger function. It is called by the `[tablename]_apply_revision` triggers, before every insert, update and delete. It sets the `RevisionNumber` of the thing that changes to the revision number of the transaction. The `RevisionNumber` is stored in the `ValueTypeDictionary` of the `Thing` table.

The trigger passes up to 3 arguments:

  1. the name of the column that holds the `Iid` of the thing to set the revision number of. With `Container`, an insert or a delete sets the revision number of the container, and an update sets the revision number of the thing itself.
  2. the schema of which `get_current_revision()` is called. When it is left out, the schema of the table is used. The tables of an `Iteration` schema pass the `EngineeringModel` schema, because an iteration has no revision numbers of its own.
  3. the schema of the container. When it is set, an insert or a delete also sets the revision number of the container in that schema. When an update moves a thing to another container, the revision numbers of the old and the new container are set.

It does two more things:

  - On an insert in the `Thing` table, it sets the `RevisionNumber` in the new row.
  - On an insert in the `Iteration` table, it updates the `IterationRevisionLog` table: the `ToRevision` of the iteration that was active is set, and a row for the new iteration is added.

#### process_timetravel_before()

A trigger function. It is called by the `[TableName]_audit_prepare` triggers, before every update. When `audit_enabled` is `true`, it sets the `ValidFrom` of the new row to the time of the transaction and the `ValidTo` to `infinity`.

#### process_timetravel_after()

A trigger function. It is called by the `[TableName]_audit_log` triggers, after every insert, update and delete. It adds a row to the `[TableName]_Audit` table:

| Statement | Row that is added | `Action` | When |
| --------- | ----------------- | -------- | ---- |
| insert | the new row | `I` | always |
| update | the old row, with `ValidTo` set to the `ValidFrom` of the new row | `U` | when `audit_enabled` is `true` |
| delete | the old row, with `ValidTo` set to the time of the transaction | `D` | when `audit_enabled` is `true` |

The `Actor` of the row is the result of `get_session_user()`.

#### end_all_current_data_validity(partition_name text)

Ends the validity of all rows of a schema. The WebServices call it for an `Iteration` schema when an iteration is created from an earlier iteration, before the current data is replaced.

For every table of the schema that has an `_Audit` table, it updates all rows. The triggers above then write every row to the `_Audit` table with the time of the transaction as `ValidTo`. During the update of a cross table, the `_apply_revision` trigger of that table is disabled.

#### insert_data_from_audit(partition_name text, instant timestamp without time zone)

Fills the tables of a schema with the data of an earlier moment in time. The WebServices call it for an `Iteration` schema when an iteration is created from an earlier iteration, after the current data has been deleted.

  - It sets all constraints to `DEFERRED`.
  - For every table that has an `_Audit` table, it inserts the rows of the `_Audit` table that were valid at `instant`: `"Action" <> 'I' AND "ValidFrom" < instant AND "ValidTo" >= instant`.
  - These inserts make the triggers write new `I` rows to the `_Audit` table. Such a new row is deleted again when the thing still has its original `I` row, so that every thing keeps the `Actor` that created it.

#### delete_thing_record()

A trigger function. It is called by the `[TableName]_Thing_Delete_Trigger` triggers, after a delete. It deletes the row with the same `Iid` from the `Thing` table of the schema. The foreign keys then delete the rows of that thing from the tables of the other superclasses.

### EngineeringModel

Every `EngineeringModel_[EngineeringModel_Iid]` schema has these functions:

  - `get_current_revision()`: the same as the function of the `SiteDirectory`, with the `RevisionRegistry` table and the `Revision` sequence of the engineering model. Every engineering model has its own revision numbers. It is also the default value of the `FromRevision` column of the `IterationRevisionLog` table.
  - `delete_thing_record()`: the same as the function of the `SiteDirectory`, for the `Thing` table of this schema.

### Iteration

Every `Iteration_[EngineeringModel_Iid]` schema has these functions:

  - `delete_thing_record()`: the same as the function of the `SiteDirectory`, for the `Thing` table of this schema.
  - `actualfinitestate_cleanup()`: a trigger function. It is called by the `actualfinitestate_possiblestate_cleanup` trigger, after a row is deleted from the `ActualFiniteState_PossibleState` table. It deletes the `ActualFiniteState` of that row from the `Thing` table: an actual finite state cannot exist without one of its possible states.

### public

  - `clear_schemas()`: drops all schemas of the database, except `public` and the schemas of PostgreSQL itself. It is created and called by the WebServices when the server is seeded, see [[Seed and Restore|ICD#seed-and-restore]].

### Where the functions are defined

| Function | Script in `CDP4Orm` |
| -------- | ------------------- |
| the functions that read from `transaction_info`, `get_current_revision()`, `process_timetravel_before()`, `process_timetravel_after()` | `AutoGenStructure/01_SiteDirectory_setup.sql` |
| `get_current_revision()` of an engineering model | `AutoGenStructure/04_EngineeringModel_setup.sql` |
| `revision_management()` | `AutoGenStructure/01_SiteDirectory_setup.sql`, replaced by `MigrationScript/SiteDirectory_20191121_4_0_0_2_Update_Revision_Management.sql` |
| `delete_thing_record()` | `MigrationScript/All_20180919_0_0_0_2_Add-Delete-Triggers.sql` |
| `end_all_current_data_validity()` | `MigrationScript/SiteDirectory_20190117_3_3_0_1_Update_All_Table.sql` |
| `insert_data_from_audit()` | `MigrationScript/SiteDirectory_20190117_3_3_0_1_Update_All_Table.sql`, replaced by `MigrationScript/SiteDirectory_20261202_11_0_0_0_Insert_Data_From_Audit_Keep_Original_Insert_Audit.sql` |
| `actualfinitestate_cleanup()` | `MigrationScript/Iteration_20000101_0_0_0_6_FiniteStateDeleteSupport.sql` |
| `clear_schemas()` | `CometServer/Modules/10-25/ExchangeFileImportApi.cs` |
