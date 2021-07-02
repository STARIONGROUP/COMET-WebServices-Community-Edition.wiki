## Triggers

### Table Triggers

**Default:**
- [ThingName]_apply_revision => SiteDirectory.revision_management
- [ThingName]_audit_log => SiteDirectory.process_timetravel_after
- [ThingName]_audit_prepare => SiteDirectory.process_timetravel_before
- [ThingName]\_thing\_delete\_trigger => Iteration\_[EngineeringModel.Iid].delete_thing_record

**Custom:**
- ActualFiniteState_PossibleFiniteState.actualfinitestate_possiblestate_cleanup
