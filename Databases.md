## Databases

### CDP4Manage
Used as an anchor database to initially create a CDP4Server database.
It is there as "proof" that a database is setup correctly so it can create a CDP4Server database.

### CDP4Server
The database that contains all the data of a CDP4-COMET database server.

### CDP4Restore
A database that is created and filled with data when data has been seeded to the CDP4Server using an Annex.C3 file by sending it to a specific route in the CDP4-COMET WebService.
The CDP4Server database can be restored to the state it was in when the CDP4Restore database was changed last using a specific route in the COMET WebService. 