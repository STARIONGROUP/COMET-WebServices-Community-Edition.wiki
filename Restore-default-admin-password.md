## Restore default admin password

When you don't remember the password of the `admin` user, there is a way to restore that to the default password `pass`.
Execute the following SQL command to the Postgres Database:

```
UPDATE "SiteDirectory"."Person_Revision" AS tbl
SET "Jsonb" = jsonb_set("Jsonb", array['password'], '"t7k5EwpVm6UGWXc0joeR3kJC64RiE5P3Qz3HRBq7Tk8="', true)
FROM (SELECT "Iid", MAX("RevisionNumber") AS "RevisionNumber"
  FROM "SiteDirectory"."Person_Revision"
  WHERE "Jsonb"->>'shortName' = 'admin'
  GROUP BY "Iid") AS sel
WHERE tbl."Iid" = sel."Iid" AND tbl."RevisionNumber" = sel."RevisionNumber"
```
