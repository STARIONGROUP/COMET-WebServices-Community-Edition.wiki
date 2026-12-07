## Views

The CDP4-COMET database has no views.

Up to version 8 of the CDP4-COMET WebServices, every schema had a `[ThingName]_View` view for every table of a class, and a `[ThingName]_Data()` function for every table. A view joined the table of a class with the tables of its superclasses and its cross tables, and returned one row per thing with all its data.

The views and the `[ThingName]_Data()` functions were removed in version 9.0.0:

  - The scripts that create a new `SiteDirectory`, `EngineeringModel` or `Iteration` schema do not create them anymore.
  - The migration `All_20240116_9_0_0_0_Cleanup_Views_Functions.sql` drops all views and all `[ThingName]_Data()` functions from the schemas of an existing database, see [[Migrations]].

The joins that the views did are now part of the SQL queries that the `Dao` classes of the [[CDP4-ORM]] generate. A thing is read in one of two ways:

  - from the `[ThingName]_Cache` table, which holds the complete thing as JSON, see [[Tables]]
  - with a query that joins the table of the class with the tables of its superclasses and its cross tables. To read the data of an earlier moment in time, this query also selects from the `[ThingName]_Audit` tables.
