# Object Relational Mapping

The CDP4-COMET data is stored in tables in a relational [[Database|Databases]]. The Web Services need to read and write that data using DTOs from the [[CDP4-SDK]] (`CDP4Common.DTO.*`). To map between DTOs and tables a custom, performance-optimised Object Relational Mapping layer is used. For each concrete class in the CDP4-COMET data model an `IXxxDao` interface and an `XxxDao` class are generated; their methods contain the SQL used to access the database.

> The CDP4-COMET data model is object-oriented and relies on inheritance. The inheritance is reflected in the database, each CDP4-COMET type (class) is represented with its own table, and in the DAO class hierarchy, where each generated DAO inherits from the DAO of its base class.

CDP4-COMET uses PostgreSQL, an ACID-compliant database with full transaction support. Every CRUD operation triggered by a request to the Web Services is performed inside a single `NpgsqlTransaction` that is threaded through every DAO call. This allows the framework to read and write multiple data types atomically and to roll back the entire request on failure.

The deeper walk-through of the code-generated read/write SQL for a representative DAO (`ElementDefinitionDao`) lives on the [[ORM Dao|ORM-Dao]] page.

## Project layout

The `CDP4Orm` project is organised so that hand-written code and generated code never collide:

  - `AutoGenDao/` : one file per concrete data-model class, containing the generated CRUD DAO and its `IXxxDao` interface. **Do not edit by hand.**
  - `AutoGenOrmHelpers/`: generated helper types used by the AutoGen DAOs.
  - `AutoGenStructure/`: generated SQL DDL for both partitions: `01..03_SiteDirectory_*` and `04..06_EngineeringModel_*` set up tables, indexes, audit/cache tables and revision-management functions and triggers. Same UML model that drives the SDK feeds this generator; regeneration happens outside this repository.
  - `Dao/`: hand-written DAO infrastructure:
    - `BaseDao.cs`: abstract root of every DAO; defines the lifecycle hooks (see below).
    - `Supplemental/`: hand-written partial classes that extend specific generated DAOs with business logic. This is where most contributor work happens (see "Extending behaviour" below).
    - `Revision/` - `RevisionDao`: querying the per-table `*_Revision` audit history; underpins the `revisionFrom` / `revisionTo` parameters on the [[REST API|ICD]].
    - `Cache/` - `CacheDao`: maintaining the `*_Cache` JSONB tables that hold the latest state for fast reads.
    - `Authentication/` - `AuthenticationPersonDao`: surfaces the `Person` row plus password material to the [[authentication subsystem|Authentication-Authorization]].
    - `Resolve/`: DTO resolution helpers used when the service layer needs the type of a `Thing` from its `Iid` alone.
    - `IDao.cs`: small marker interface; all DAOs implement it. Note that the per-type contract (`Read`/`Write`/`Update`/`Delete`) lives on the generated `IXxxDao` interfaces, **not** on `IDao`.
  - `Helper/`: small utilities (`StringExtensions.IsValidPartitionName`, `BooleanValueAndHandledResult`, `IDaoResolver`).
  - `MigrationEngine/`: discovers and applies SQL migration scripts; see [[Migrations]] for the operator view and the file-naming convention `{Domain}[_{Kind}]_{YYYYMMDD}_{Major_Minor_Patch_Build}_{Description}.sql`.
  - `MigrationScript/`: embedded SQL migration files, grouped by domain (`All`, `SiteDirectory`, `EngineeringModel`, `Iteration`).

## Partitions

Every DAO method takes a `string partition` parameter that maps directly to a PostgreSQL schema name. Three kinds of partitions are valid (`Helper/StringExtensions.cs:IsValidPartitionName`):

  - `SiteDirectory`: singleton, holds site-level reference data (organisations, persons, model catalogues, the `RevisionRegistry`).
  - `EngineeringModel_{Iid}`: one per engineering model, where `{Iid}` is the model's GUID with hyphens replaced by underscores.
  - `Iteration_{Iid}`: one per iteration of a given engineering model.

This is how CDP4-COMET isolates models inside a single database, schema-per-model rather than database-per-model, so a single Web Services instance can host many engineering models with no cross-talk.

## DAO interfaces

For every concrete class in the CDP4-COMET data model the generator produces an `IXxxDao` interface and a corresponding `XxxDao` partial class. The interface is registered with [Autofac](https://autofac.org/) and injected into the service layer in `CometServer`. Abstract data-model classes get a DAO class but no interface, since they are never instantiated as DTOs in their own right.

Each generated DAO method is asynchronous and takes the active `NpgsqlTransaction` as its first argument:

```csharp
Task<IEnumerable<CDP4Common.DTO.XXX>> ReadAsync(NpgsqlTransaction transaction, string partition, IEnumerable<Guid> ids = null, bool isCachedDtoReadEnabledAndInstant = false, DateTime? instant = null);

Task<bool> WriteAsync(NpgsqlTransaction transaction, string partition, CDP4Common.DTO.XXX xxx, CDP4Common.DTO.Thing container = null);

Task<bool> UpsertAsync(NpgsqlTransaction transaction, string partition, CDP4Common.DTO.XXX xxx, CDP4Common.DTO.Thing container = null);

Task<bool> UpdateAsync(NpgsqlTransaction transaction, string partition, CDP4Common.DTO.XXX xxx, CDP4Common.DTO.Thing container = null);

Task<bool> ReorderCollectionPropertyAsync(NpgsqlTransaction transaction, string partition, string propertyName, Guid iid, CDP4Common.Types.OrderedItem orderUpdate);

Task<bool> AddToCollectionPropertyAsync(NpgsqlTransaction transaction, string partition, string propertyName, Guid iid, object value);

Task<bool> DeleteAsync(NpgsqlTransaction transaction, string partition, Guid iid);

Task<bool> RawDeleteAsync(NpgsqlTransaction transaction, string partition, Guid iid);

Task<bool> DeleteFromCollectionPropertyAsync(NpgsqlTransaction transaction, string partition, string propertyName, Guid iid, object value);
```

`XXX` and `xxx` stand in for the concrete DTO type (e.g. `ElementDefinition`, `Parameter`).

### ReadAsync

Queries DTOs of one type from a partition.

  - `transaction` : active `NpgsqlTransaction` provided by the service layer.
  - `partition` : PostgreSQL schema (see "Partitions" above).
  - `ids` : optional filter; if `null` or empty all rows are returned.
  - `isCachedDtoReadEnabledAndInstant` : when `true`, reads from the JSONB `*_Cache` table (latest state only, fastest path). When `false`, reads with a query that joins the table of the class with the tables of its superclasses and its cross tables, which can return historical state via `instant`.
  - `instant` : optional point-in-time. When supplied (and the cache path is not used), the read returns the state of the row as it was at that timestamp by also selecting from the `*_Audit` tables. This is what powers historical queries from the [[REST API|ICD]].

The full SQL of a representative read, including the `MapToDto` shape, is on [[ORM Dao|ORM-Dao]].

### WriteAsync

INSERTs a new row. Scalar (value-type) properties are stored together as a single `hstore` column called `ValueTypeDictionary`; reference (association/composite-aggregation) properties are stored as `uuid` columns or in dedicated link tables (see "Collection properties" below). The base-class properties are persisted by delegating up the DAO inheritance chain, terminating at `ThingDao`.

`WriteAsync` calls `BeforeWriteAsync` first; if the hook reports `IsHandled = true`, the auto-generated INSERT is skipped (the supplemental class has taken full responsibility). Otherwise the generated INSERT runs, then `AfterWriteAsync` is awaited and its result becomes the method's return value.

### UpsertAsync

INSERTs the row if it doesn't exist, UPDATEs it otherwise. Used by the Annex C.3 [[exchange-file import|architecture-overview]] flow where existing iterations may be re-imported.

### UpdateAsync

UPDATEs an existing row. Only the columns owned by the concrete class itself are written here — base-class columns are updated by the parent DAO's `UpdateAsync`, which the generated method calls into.

### ReorderCollectionPropertyAsync

Operates on **ordered** collection properties (e.g. `Iteration.Option`). The link table for an ordered collection has a `Sequence` column; this method updates that column for a single `(iid, value)` pair. The `OrderedItem.K` field carries the new sequence number and `OrderedItem.V` carries the target GUID.

### AddToCollectionPropertyAsync

INSERTs a row into the link table for a collection property. The `propertyName` selects which link table to use (one DAO can own several). For ordered collections the value must be an `OrderedItem`; for unordered collections it is the target `Guid` directly. Each generated DAO also exposes typed convenience methods such as `AddReferencedElementAsync` that wrap this generic entry point.

### DeleteAsync

DELETEs a row, cascading up the inheritance chain. Wraps `BeforeDeleteAsync` / `AfterDeleteAsync`. Most cascades are handled by foreign-key `ON DELETE CASCADE` constraints in the generated DDL; supplemental DAOs add cascades that cannot be expressed structurally.

### RawDeleteAsync

DELETEs the row at the current class's table only, without invoking the lifecycle hooks. Used by internal flows (e.g. iteration freezing) where a higher-level method has already taken responsibility for hook semantics and only needs the row removed.

### DeleteFromCollectionPropertyAsync

DELETEs a row from a link table — the inverse of `AddToCollectionPropertyAsync`.

## DAO classes and the BaseDao hook contract

All DAOs inherit, directly or transitively, from `Dao/BaseDao.cs`. `BaseDao` defines the hook contract that supplemental partial classes override to add business logic without touching generated SQL:

```csharp
public virtual Task<BooleanValueAndHandledResult> BeforeWriteAsync(
    NpgsqlTransaction transaction, string partition, Thing thing, Thing container,
    Dictionary<string, string> valueTypeDictionaryAdditions);

public virtual Task<bool> AfterWriteAsync(
    bool writeResult, NpgsqlTransaction transaction, string partition, Thing thing, Thing container);

public virtual Task<BooleanValueAndHandledResult> BeforeUpdateAsync(
    NpgsqlTransaction transaction, string partition, Thing thing, Thing container,
    Dictionary<string, string> valueTypeDictionaryAdditions);

public virtual Task<bool> AfterUpdateAsync(
    bool updateResult, NpgsqlTransaction transaction, string partition, Thing thing, Thing container);

public virtual Task<BooleanValueAndHandledResult> BeforeDeleteAsync(
    NpgsqlTransaction transaction, string partition, Guid iid);

public virtual Task<bool> AfterDeleteAsync(
    bool deleteResult, NpgsqlTransaction transaction, string partition, Guid iid);
```

The `BeforeXxxAsync` hooks return a `BooleanValueAndHandledResult` struct with two fields:

  - `Value` : `true` if the hook's own work succeeded; passed forward as the `writeResult` / `updateResult` / `deleteResult` argument to the matching `AfterXxxAsync`.
  - `IsHandled` : when `true`, the generated CRUD body is **skipped entirely**. Use this when the supplemental class needs to take full control (e.g. to swap in a different SQL statement). When `false` the generated SQL runs as normal after the hook.

The default `BaseDao` implementations are not no-ops — `BeforeWriteAsync` stamps `Thing.ModifiedOn` (and `CreatedOn` for `ITimeStampedThing`) from the server-side `SiteDirectory.get_transaction_time()` function, and `BeforeUpdateAsync` stamps `ModifiedOn`. If you override these without calling `base.BeforeWriteAsync(...)` you lose the timestamp behaviour.

`valueTypeDictionaryAdditions` is the supported way to inject extra `hstore` keys into the row being written. Add your key/value pairs to that dictionary inside `BeforeWriteAsync` or `BeforeUpdateAsync` and the generated SQL will merge them into the `ValueTypeDictionary` column. Custom DTO mapping is required to read the value back out again, since the generated `MapToDto` won't know about the new key.

`BaseDao` also exposes a few protected helpers that supplemental classes use: `IsDerived(thing, propertyName)` for skipping read-only properties, `MapJsonbToDto(reader)` for cache-table reads, `GetTransactionDateTimeAsync(transaction)` for server-clock timestamps, and `ExecuteAndLogCommand(command)` / `LogCommand(command)` for SQL tracing.

## Extending behaviour with supplemental DAOs

When a class needs business logic that the generator cannot express, add a hand-written partial class under `Dao/Supplemental/` that pairs with the generated `XxxDao`. Examples currently in the codebase:

  - `Dao/Supplemental/PersonDao.cs` : overrides `BeforeUpdateAsync` to detect a tokenised password-change marker on `Person.Password` and replace it with a salted hash before the row is written.
  - `Dao/Supplemental/IterationDao.cs` : adds operations that have no equivalent in the generated CRUD: `SetIterationValidityEndAsync`, `InsertDataFromAuditAsync`, `MoveToNextIterationFromLastAsync`. These manage the [[Cyclic-Cycles]] iteration-number state machine and copy data from audit tables when an iteration is frozen.
  - `Dao/Supplemental/EngineeringModelDao.cs` : exposes `GetNextIterationNumberAsync`, `ResetIterationNumberSequenceStartNumberAsync`, `ModifyIdentifierAsync` for managing per-model iteration sequences and identifier rewrites.
  - `Dao/Supplemental/EngineeringModelSetupDao.cs`, `IterationSetupDao.cs`, `PublicationDao.cs`, `DomainOfExpertiseDao.cs` : each adds the small bits of cross-table or sequence-aware behaviour that don't fit the generic CRUD shape.

Pattern for adding a new supplemental DAO:

  1. Create `Dao/Supplemental/XxxDao.cs` declaring `public partial class XxxDao` in the `CDP4Orm.Dao` namespace.
  2. Override the relevant `BeforeXxxAsync` / `AfterXxxAsync` hook(s). Call `base....` first unless you intentionally want to drop the timestamp behaviour.
  3. To take full control of the SQL in a hook, return `new BooleanValueAndHandledResult(value: true, isHandled: true)` and run your own `NpgsqlCommand` against the supplied `transaction`.
  4. If your operation is genuinely new (not a CRUD variant), declare it on a hand-written `IXxxDao` partial in the same folder so the service layer can depend on the interface, not the concrete class.

## Caching, revisions and time-travel

Three storage shapes coexist in each partition and matter when extending the ORM:

  - **Per-class tables** (e.g. `ElementDefinition`) — the source of truth, normalised. `WriteAsync`/`UpdateAsync`/`DeleteAsync` all target these.
  - **`*_Revision` audit tables** — populated by database triggers on every INSERT/UPDATE/DELETE; the source of historical state. `RevisionDao` and the `instant` parameter on `ReadAsync` work against these.
  - **`*_Cache` JSONB tables** — fast-read materialisation of the latest state, kept in sync by `CacheDao` writes triggered by the generated DAO methods. `isCachedDtoReadEnabledAndInstant = true` reads from here.

If you add a new property to a data-model class, all three shapes update through code generation; supplemental DAOs only need to step in when you want to read or persist something *outside* the model (typically via `valueTypeDictionaryAdditions`).
