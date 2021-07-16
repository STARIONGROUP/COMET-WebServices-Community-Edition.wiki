## Triggers

### Table Triggers

**Default:**
- [ThingName]_apply_revision => Executes SiteDirectory.revision_management
- [ThingName]_audit_log => Executes SiteDirectory.process_timetravel_after
- [ThingName]_audit_prepare => Executes SiteDirectory.process_timetravel_before
- [ThingName]\_thing\_delete\_trigger => Executes Trigger Function delete_thing_record() that deletes the specific Thing's counterpart in the Thing table.

**Custom:**
- Iteration\_[EngineeringModel.Iid].ActualFiniteState_PossibleState.actualfinitestate_possiblestate_cleanup => Executes Iteration\_[EngineeringModel.Iid].actualfinitestate_cleanup() that is responsible for deleting the related ActualFiniteState from the Thing table.
