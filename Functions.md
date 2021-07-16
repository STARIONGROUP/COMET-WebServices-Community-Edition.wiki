## Functions

**SiteDirectory:** 
**[ThingName]_Data()**
For every normal Thing table, a Function exists that gets data from the (normal) [ThingName] table and combines that with data from the [ThingName_Audit] table, based on the current Session instant.


- SiteDirectory.end_all_current_data_validity(partition_name text)
- get_audit_enabled()
- get_current_revision()
- get_session_instant()
- get_session_timeframe_start()
- get_session_user()
- get_transaction_time()
- insert_data_from_audit(partition_name text, instant timestamp without time zone))

**EngineeringModel**
- [ThingName]_Data()
- get_current_revision()

**Iteration**
- [ThingName]_Data()

