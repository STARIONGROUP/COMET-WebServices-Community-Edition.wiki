# Migrations

The CDP4-COMET Web Services ship database migrations as embedded SQL resources inside the [[CDP4-ORM]] assembly. The migration engine applies them once in a single transaction at server startup, and re-runs the applicable subset whenever a new `EngineeringModel` or `Iteration` partition is created. This page describes the runtime behaviour, the script naming convention, and the conventions a contributor must follow when adding a new migration script.

See also: [[CDP4-ORM]] for the partition model, [[CometServer Services|CometServer-Services]] for how the engine fits into the startup hosted service, and [[Upgrade]] for the PostgreSQL version each release targets.

## Engine architecture

The engine is split across two cooperating classes:

- **`CDP4Orm.MigrationEngine.MigrationService`** (`CDP4Orm/MigrationEngine/MigrationService.cs`): the script discovery and per-partition application service. It loads scripts via `Assembly.GetManifestResourceNames()` filtered by namespace prefix `CDP4Orm.MigrationScript.`, parses each into a `MigrationMetaData`, instantiates the matching `MigrationBase` subclass (`GenericMigration` / `NonThingTableMigration` / `ThingAuditTableMigration`), and exposes `ApplyMigrationsAsync(transaction, partition, isStartup)` to apply a partition-scoped subset.
- **`CometServer.MigrationEngine.MigrationEngine`** (`CometServer/MigrationEngine/MigrationEngine.cs`): the startup orchestrator. Registered as a singleton in `Startup.cs` and invoked once by `CometStartUpService` (`CometServer/Health/CometStartUpService.cs`). It opens an `NpgsqlTransaction`, enumerates schemas via `select nspname from pg_catalog.pg_namespace`, filters by prefix (`SiteDirectory*`, `EngineeringModel*`, `Iteration*`), reads already-applied versions from `"SiteDirectory"."MigrationManagement"`, and runs the remaining migrations in three passes ordered by `Version`: SiteDirectory + All on SiteDirectory schemas, then EngineeringModel + All on EngineeringModel schemas, then Iteration + All on Iteration schemas. The whole thing commits or rolls back as one transaction; a failure terminates startup.

## Runtime

The engine applies migrations in two situations:

1. **At server startup**, via `MigrateAllAtStartUpAsync` orchestrated by `CometStartUpService`. This is the global pass that walks every existing schema in the database and brings them up to date.
2. **When a new partition is created** (a new `EngineeringModel` or `Iteration`), via the per-partition path through `IMigrationService.ApplyMigrationsAsync` with `isStartup: false`. This re-applies every migration relevant to that single partition so that the freshly-created schema lands at the same level as the rest of the database.

`OnStartUpOnly` migrations are skipped on the per-partition path; they only run during the global startup pass. This is the discriminator behind the `OnStartUpOnly` migration class — use it for scripts that affect global state (extensions, autovacuum settings, role-level configuration) and would either fail or be redundant when applied to a brand-new partition.

The applied set is recorded in `"SiteDirectory"."MigrationManagement"`, with the columns `version`, `name`, `date`, `scope`, `resource_name`. Inserts use `ON CONFLICT ("version") DO NOTHING` (`MigrationBase.cs`), so re-applying a migration whose version is already known is a no-op. Because `version` is the dedup key, **the version of every script must be unique across the entire script set** — duplicates silently lose their effect.

The startup migration runs before `/health/startup` returns 200; expensive scripts therefore extend boot time and the readiness signal that container orchestration relies on.

## Scripts location and convention

Scripts live as **EmbeddedResource** files under `CDP4Orm/MigrationScript/`, declared in `CDP4Orm.csproj`. Only `*.sql` resources directly under the `CDP4Orm.MigrationScript.` namespace are picked up; the `Old_WithViews/` subfolder holds retired material that the engine intentionally does not load.

Scripts must be compatible with the PostgreSQL version that the active `cdp4-database-community-edition` image targets — currently PostgreSQL 16. See [[Upgrade]] for the version that ships with each release.

To verify a new script is correctly embedded, build `CDP4Orm` (`dotnet build CDP4Orm`) and inspect the assembly: `assembly.GetManifestResourceNames()` must return the new file's resource name.

## Script naming convention

The migration engine matches every script name against a regex (`MigrationMetaData.cs`):

```
^(?<applicableDomain>[a-zA-Z]+)(_(?<migrationClass>[a-zA-Z]+))?_(?<date>\d{8})_(?<version>\d+_\d+_\d+_\d+)_(?<name>.*\.sql)$
```

| Group | Meaning |
| --- | --- |
| `applicableDomain` | The kind of partition the script applies to. One of `SiteDirectory`, `EngineeringModel`, `Iteration`, or `All` (the engine then runs the script across every applicable schema, e.g. every `Iteration_*` partition for `Iteration`-scoped scripts). |
| `migrationClass` | Optional. Selects which handler runs the script. Supported values: `NonThingTableMigrationTemplate`, `ThingAuditTableMigrationTemplate`, `OnStartUpOnly`. When omitted, the `GenericMigration` handler is used. |
| `date` | The `yyyyMMdd` date the script was added. |
| `version` | The CDP4-COMET Web Services version the script targets, written as four `_`-separated integers (each may be more than one digit). The engine orders scripts by parsed `Version`, oldest first. **Versions must be unique across all scripts.** |
| `name` | A human-readable suffix, ending in `.sql`. |

### Examples (taken from `CDP4Orm/MigrationScript/`)

1. `All_20180919_0_0_0_2_Add-Delete-Triggers.sql` — applies to every partition; runs through the default `GenericMigration` handler; bundled with version 0.0.0 of the Web Services as the second migration script of that release.
2. `All_NonThingTableMigrationTemplate_20180919_0_0_0_3_Add-Delete-Triggers.sql` — applies to every partition; processed by the `NonThingTableMigration` handler so the script body is templated against every non-`Thing` table in the partition.
3. `All_OnStartUpOnly_20200810_6_2_0_0_Autovacuum.sql` — applies to every partition, but only at server startup. Skipped when a new `EngineeringModel` or `Iteration` partition is created later.
4. `All_ThingAuditTableMigrationTemplate_20231030_8_0_0_0_Add_Audit_Iid_Index.sql` — applies to every partition; processed by the `ThingAuditTableMigration` handler so the script runs against every `*_Audit` table in the partition.

## Replacement tokens

The handlers replace a small set of tokens in the script body before execution. A contributor authoring a templated script must use exactly these spellings:

| Token | Replaced with | Honoured by |
| --- | --- | --- |
| `SchemaName_Replace` | The current applicable schema name (e.g. `EngineeringModel_<iid>`) | All handlers (`MigrationBase.cs:43`) |
| `TABLE_REPLACE` | The current table name in the partition | `NonThingTableMigration`, `ThingAuditTableMigration` (`ThingTableMigrationBase.cs:50`) |
| `EngineeringModel_Replace` | The sibling `EngineeringModel_<iid>` schema | `GenericMigration` for `Iteration`-scoped scripts only (`GenericMigration.cs`) |

The `EngineeringModel_Replace` substitution is what allows an `Iteration_*` partition migration to also reach into its sibling `EngineeringModel_*` schema. It is set by `GenericMigration` only when the script's applicable domain is `Iteration` and the partition name starts with `Iteration_`.

## Migration-script handlers

### GenericMigration

Source: `CDP4Orm/MigrationEngine/GenericMigration.cs`. The default handler. Reads the script as-is, substitutes `SchemaName_Replace` (and, for `Iteration`-scoped scripts, `EngineeringModel_Replace`), and executes it once per applicable schema.

### NonThingTableMigration

Source: `CDP4Orm/MigrationEngine/NonThingTableMigration.cs`. Used for scripts that must be templated against every non-`Thing` table in a partition. The handler enumerates `information_schema.tables` for the partition, applies the filter `tableName != "Thing" && thingTypes.Contains(tableName)` (`NonThingTableMigration.cs:64-67`) to obtain the list, then concatenates the script with `TABLE_REPLACE` and `SchemaName_Replace` substituted per table and runs the result as one batch.

### ThingAuditTableMigration

Source: `CDP4Orm/MigrationEngine/ThingAuditTableMigration.cs`. Same shape as `NonThingTableMigration` but the filter (`ThingAuditTableMigration.c`) selects `*_Audit` tables whose stripped prefix is a known `Thing` type. Used for migrations that touch the audit tables.

### OnStartUpOnly

Not a separate handler. `OnStartUpOnly` is a value of the `MigrationScriptKind` enum (`MigrationMetaData.cs:39-50`) recognised in the second position of the file name. Scripts carrying this marker are loaded normally but skipped by `MigrationService.GetMigrations` when called with `isStartup: false` (`MigrationService.cs:94-98`). The handler that ultimately runs the script is the default `GenericMigration` (i.e. the same handler the script would have used had it been named without the marker).

### Adding a new handler

Any new handler must derive from `MigrationBase` for free-form scripts, or from `ThingTableMigrationBase` if it needs to loop over per-`Thing` tables (`ThingTableMigrationBase.cs`). When deriving from `ThingTableMigrationBase`, override:

- `ApplyFilter(thingTypes, tableName)` — return `true` for tables the migration should be templated against.
- `GetTableNameTemplate()` — a short string used in log messages (e.g. `"Non-Thing"`, `"Thing Audit"`).

The new `MigrationScriptKind` value must be added to the enum and to the `switch` in `MigrationService.GetMigrations` (`MigrationService.cs`).

## See also

- [[CDP4-ORM]] — the partition layout (`SiteDirectory`, `EngineeringModel_<iid>`, `Iteration_<iid>`).
- [[CometServer Services|CometServer-Services]] — how the migration engine is wired into the startup hosted service.
- [[Upgrade]] — the PostgreSQL version each release targets and the upgrade procedure for the database container.
