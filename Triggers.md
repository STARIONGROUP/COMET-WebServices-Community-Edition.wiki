## Triggers

The triggers of the CDP4-COMET database keep the revision numbers and the history of the data up to date, so that the CDP4-COMET WebServices do not have to do this for every `INSERT`, `UPDATE` and `DELETE` statement. All triggers are row triggers (`FOR EACH ROW`) and call a trigger function, see [[Functions]].

> The names of the triggers are created without quotes, so PostgreSQL stores them in lower case: the audit triggers of the `ElementDefinition` table are found as `elementdefinition_audit_prepare` and `elementdefinition_audit_log`.

### Default

| Trigger | On | Fires | Calls |
| ------- | -- | ----- | ----- |
| `[TableName]_audit_prepare` | every table of a class and every cross table | before update | `"SiteDirectory".process_timetravel_before()` |
| `[TableName]_audit_log` | every table of a class and every cross table | after insert, update and delete | `"SiteDirectory".process_timetravel_after()` |
| `[tablename]_apply_revision` | the `Thing` table, every table that has a `Container` column and every cross table | before insert, update and delete. On the `Thing` table: before insert only | `"SiteDirectory".revision_management(...)` |
| `[TableName]_Thing_Delete_Trigger` | every table of a class, except the `Thing` table | after delete | `delete_thing_record()` of the schema of the table |

**[TableName]_audit_prepare**

Sets the `ValidFrom` of the updated row to the time of the transaction and the `ValidTo` to `infinity`. The row in the table is always the row that is valid now.

**[TableName]_audit_log**

Adds a row to the `[TableName]_Audit` table: the new row after an insert, and the row as it was before an update or a delete, with the `ValidTo` set to the moment it stopped being valid. The audit tables hold the history of the data, see [[Tables]].

Both audit triggers only act on an update or a delete when `audit_enabled` in the `transaction_info` table is `true`. An insert is always written to the audit table.

**[tablename]_apply_revision**

Sets the `RevisionNumber` of the thing that changes to the revision number of the transaction. When a thing is added to or removed from its container, or moved to another container, the `RevisionNumber` of the container is set as well.

The trigger passes arguments to `revision_management`, which differ per table:

```
CREATE TRIGGER elementdefinition_apply_revision
  BEFORE INSERT OR UPDATE OR DELETE
  ON "Iteration_REPLACE"."ElementDefinition"
  FOR EACH ROW
  EXECUTE PROCEDURE "SiteDirectory".revision_management('Container', 'EngineeringModel_REPLACE', 'EngineeringModel_REPLACE');
```

  1. the column that holds the `Iid` of the thing to set the revision number of: `Container` on the table of a contained thing, `Iid` on the `Thing` table, and the column of the owning class on a cross table, such as `ElementDefinition` on `ElementDefinition_ReferencedElement`
  2. the schema that hands out the revision number: `SiteDirectory`, or the schema of the engineering model. The tables of an `Iteration` schema pass the schema of their engineering model.
  3. the schema of the container. A cross table does not pass it.

A table of a class that has no `Container` column of its own, such as `ElementBase`, `DefinedThing` or `AndExpression`, has no `_apply_revision` trigger. The revision number is set by the trigger on the table that has the `Container` column: `ElementDefinition` for an element definition, `BooleanExpression` for an and-expression.

**[TableName]_Thing_Delete_Trigger**

Deletes the row with the same `Iid` from the `Thing` table when a row is deleted from the table of a class. The foreign keys between the tables of a class and its superclasses then delete the other rows of the thing, so a thing is always deleted completely.

These triggers are not part of the scripts that create the schemas. They are added by the migration `All_NonThingTableMigrationTemplate_20180919_0_0_0_3_Add-Delete-Triggers.sql`, which is applied to every table of a class in every schema, see [[Migrations]].

### Custom

**Iteration\_[EngineeringModel_Iid].ActualFiniteState_PossibleState.actualfinitestate_possiblestate_cleanup**

Fires after a row is deleted from the `ActualFiniteState_PossibleState` cross table, and calls `actualfinitestate_cleanup()` of the `Iteration` schema. This function deletes the `ActualFiniteState` of that row from the `Thing` table, because an actual finite state cannot exist without one of its possible states. The trigger only fires for a delete that is not caused by another trigger (`pg_trigger_depth() < 1`).

It is added by the migration `Iteration_20000101_0_0_0_6_FiniteStateDeleteSupport.sql`.
