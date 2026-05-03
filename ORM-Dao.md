This page is the deeper code walk-through that pairs with [[CDP4-ORM]]. It uses the generated `ElementDefinitionDao` from `CDP4Orm/AutoGenDao/ElementDefinitionDao.cs` as a running example. For the high-level architecture (project layout, partitions, supplemental DAO patterns, the three storage shapes), read [[CDP4-ORM]] first.

## BaseDao

`BaseDao` (`CDP4Orm/Dao/BaseDao.cs`) is the abstract super class from which every generated and hand-written DAO inherits. It defines six asynchronous lifecycle hooks that supplemental partial classes override to inject business logic without touching generated SQL:

  - `BeforeWriteAsync(transaction, partition, thing, container, valueTypeDictionaryAdditions)` — runs before the generated INSERT.
  - `AfterWriteAsync(writeResult, transaction, partition, thing, container)` — runs after.
  - `BeforeUpdateAsync(transaction, partition, thing, container, valueTypeDictionaryAdditions)` — runs before the generated UPDATE.
  - `AfterUpdateAsync(updateResult, transaction, partition, thing, container)` — runs after.
  - `BeforeDeleteAsync(transaction, partition, iid)` — runs before the generated DELETE.
  - `AfterDeleteAsync(deleteResult, transaction, partition, iid)` — runs after.

The three `Before…Async` hooks return `Task<BooleanValueAndHandledResult>` (`CDP4Orm/Helper/BooleanValueAndHandledResult.cs`). The struct exposes two fields: `Value` (success — flowed forward as the `…Result` argument to the matching `After…Async`) and `IsHandled` (when `true`, the generated CRUD body is skipped because the supplemental class has taken full control).

The default `BeforeWriteAsync` stamps `Thing.ModifiedOn` (and `CreatedOn` for `ITimeStampedThing`) from `SiteDirectory.get_transaction_time()`; `BeforeUpdateAsync` stamps `ModifiedOn`. Override carefully: forgetting to call `base.…` drops the timestamp behaviour.

## Generated Dao Classes

For each class in the CDP4-COMET data model a `Dao` class is generated. For each **concrete** class an `IDao` interface is generated as well, which the corresponding `Dao` class implements.

> The `IXxxDao` interfaces are registered with [Autofac](https://autofac.org/) and injected into the service classes of the `CometServer` project via property injection.

The code snippets below are taken verbatim from [ElementDefinitionDao](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/blob/master/CDP4Orm/AutoGenDao/ElementDefinitionDao.cs).

### Class definition

Each generated `Dao` inherits from its super class according to the CDP4-COMET Data Model. Concrete classes also implement the corresponding `IDao` interface. `ElementDefinitionDao` derives from `ElementBaseDao` and implements `IElementDefinitionDao`:

```csharp
public partial class ElementDefinitionDao : ElementBaseDao, IElementDefinitionDao
```

The class is `partial`: hand-written extensions (typically under `CDP4Orm/Dao/Supplemental/`) live in a separate file and merge at compile time.

### ReadAsync

The `ReadAsync` method exposes two paths. The first reads from the JSONB cache (`ElementDefinition_Cache`) for fast latest-state queries; the second reads through the per-class view for full-fidelity reads, including time-travel via `instant`.

  - `NpgsqlTransaction transaction` — the [Npgsql](https://www.npgsql.org/) transaction shared with every other DAO call in the same request.
  - `string partition` — the [PostgreSQL Schema](https://www.postgresql.org/docs/current/ddl-schemas.html) holding the data, e.g. `SiteDirectory` or `EngineeringModel_{Iid}`.
  - `IEnumerable<Guid> ids` — optional filter; if `null` or empty, all rows are returned.
  - `bool isCachedDtoReadEnabledAndInstant` — `true` reads from the cache table (latest only); `false` reads through the view (supports `instant`).
  - `DateTime? instant` — optional point-in-time. When set (and the cache path is not used), the read returns the row state as of that timestamp by joining onto the `*_Revision` audit tables. Powers historical queries from the [[REST API|ICD]].

```csharp
public virtual async Task<IEnumerable<CDP4Common.DTO.ElementDefinition>> ReadAsync(NpgsqlTransaction transaction, string partition, IEnumerable<Guid> ids = null, bool isCachedDtoReadEnabledAndInstant = false, DateTime? instant = null)
{
    var result = new List<ElementDefinition>();

    await using (var command = new NpgsqlCommand())
    {
        var sqlBuilder = new System.Text.StringBuilder();

        if (isCachedDtoReadEnabledAndInstant)
        {
            sqlBuilder.AppendFormat("SELECT \"Jsonb\", \"Actor\" FROM \"{0}\".\"ElementDefinition_Cache\"", partition);
            sqlBuilder.Append(this.BuildJoinForActorProperty(partition));

            if (ids != null && ids.Any())
            {
                sqlBuilder.Append(" WHERE \"Iid\" = ANY(:ids)");
                command.Parameters.Add("ids", NpgsqlDbType.Array | NpgsqlDbType.Uuid).Value = ids;
            }

            sqlBuilder.Append(";");

            command.Connection = transaction.Connection;
            command.Transaction = transaction;
            command.CommandText = sqlBuilder.ToString();

            await using (var reader = await command.ExecuteReaderAsync())
            {
                while (await reader.ReadAsync())
                {
                    var thing = this.MapJsonbToDto(reader);
                    if (thing != null)
                    {
                        result.Add(thing as ElementDefinition);
                    }
                }
            }
        }
        else
        {
            sqlBuilder.Append(this.BuildReadQuery(partition, instant));

            if (ids != null && ids.Any())
            {
                sqlBuilder.Append(" WHERE \"Iid\" = ANY(:ids)");
                command.Parameters.Add("ids", NpgsqlDbType.Array | NpgsqlDbType.Uuid).Value = ids;
            }

            if (instant.HasValue && instant.Value != DateTime.MaxValue)
            {
                command.Parameters.Add("instant", NpgsqlDbType.Timestamp).Value = instant;
            }

            sqlBuilder.Append(";");

            command.Connection = transaction.Connection;
            command.Transaction = transaction;
            command.CommandText = sqlBuilder.ToString();

            await using (var reader = await command.ExecuteReaderAsync())
            {
                while (await reader.ReadAsync())
                {
                    result.Add(this.MapToDto(reader));
                }
            }
        }
    }

    return result;
}
```

`BuildReadQuery(partition, instant)` and `BuildJoinForActorProperty(partition)` are declared on `IDao` (`CDP4Orm/Dao/IDao.cs`); the generated DAO supplies the per-class implementations. The actual JOIN onto the `*_Revision` table for time-travel reads lives in those builders, not in the per-method body shown here.

`MapToDto` converts a flat record-set row from the per-class view into a strongly-typed DTO. Because the DAOs and the SQL schema are both generated from the CDP4-COMET data model, hard-coded mapping outperforms reflection-based ORMs such as [Dapper](https://github.com/StackExchange/Dapper), [NHibernate](https://nhibernate.info/), or [Entity Framework](https://learn.microsoft.com/en-us/ef/) at this scale:

```csharp
public virtual CDP4Common.DTO.ElementDefinition MapToDto(NpgsqlDataReader reader)
{
    string tempModifiedOn;
    string tempName;
    string tempShortName;
    string tempThingPreference;

    var valueDict = (Dictionary<string, string>)reader["ValueTypeSet"];
    var iid = Guid.Parse(reader["Iid"].ToString());
    var revisionNumber = int.Parse(valueDict["RevisionNumber"]);

    var dto = new CDP4Common.DTO.ElementDefinition(iid, revisionNumber);
    dto.Actor = reader["Actor"] is DBNull ? (Guid?)null : Guid.Parse(reader["Actor"].ToString());
    dto.Alias.AddRange(Array.ConvertAll((string[])reader["Alias"], Guid.Parse));
    dto.Category.AddRange(Array.ConvertAll((string[])reader["Category"], Guid.Parse));
    dto.ContainedElement.AddRange(Array.ConvertAll((string[])reader["ContainedElement"], Guid.Parse));
    dto.Definition.AddRange(Array.ConvertAll((string[])reader["Definition"], Guid.Parse));
    dto.ExcludedDomain.AddRange(Array.ConvertAll((string[])reader["ExcludedDomain"], Guid.Parse));
    dto.ExcludedPerson.AddRange(Array.ConvertAll((string[])reader["ExcludedPerson"], Guid.Parse));
    dto.HyperLink.AddRange(Array.ConvertAll((string[])reader["HyperLink"], Guid.Parse));
    dto.OrganizationalParticipant.AddRange(Array.ConvertAll((string[])reader["OrganizationalParticipant"], Guid.Parse));
    dto.Owner = Guid.Parse(reader["Owner"].ToString());
    dto.Parameter.AddRange(Array.ConvertAll((string[])reader["Parameter"], Guid.Parse));
    dto.ParameterGroup.AddRange(Array.ConvertAll((string[])reader["ParameterGroup"], Guid.Parse));
    dto.ReferencedElement.AddRange(Array.ConvertAll((string[])reader["ReferencedElement"], Guid.Parse));

    if (valueDict.TryGetValue("ModifiedOn", out tempModifiedOn))
    {
        dto.ModifiedOn = Utils.ParseUtcDate(tempModifiedOn);
    }

    if (valueDict.TryGetValue("Name", out tempName))
    {
        dto.Name = tempName.UnEscape();
    }

    if (valueDict.TryGetValue("ShortName", out tempShortName))
    {
        dto.ShortName = tempShortName.UnEscape();
    }

    if (valueDict.TryGetValue("ThingPreference", out tempThingPreference) && tempThingPreference != null)
    {
        dto.ThingPreference = tempThingPreference.UnEscape();
    }

    return dto;
}
```

The `ValueTypeSet` column is a PostgreSQL `hstore` carrying every scalar property as a key-value string. The `Alias`/`Category`/etc. columns are arrays of GUIDs, materialised by the view from the `Class_Property` link tables (see "Collection properties" below).

The cache path uses `MapJsonbToDto` from `BaseDao` instead, which deserialises a single `Jsonb` column into a `Thing` and layers the `Actor` GUID from the second column. Because the cache table only stores the latest revision, this path cannot answer historical queries — hence the parameter name `isCachedDtoReadEnabledAndInstant` (the cache path is "instant" in the sense of "now", not in the sense of `DateTime instant`).

### WriteAsync

The `Write` method INSERTs new data. Scalar properties are persisted into the `ValueTypeDictionary` `hstore` on each base-class table; reference properties (associations, composite aggregations) are stored either as `uuid` columns or in dedicated link tables. The base-class slice of the row is persisted by delegating up the DAO inheritance chain (here: `base.WriteAsync` → `ElementBaseDao.WriteAsync` → … → `ThingDao.WriteAsync`).

  - `NpgsqlTransaction transaction` — shared transaction.
  - `string partition` — schema to write into.
  - `CDP4Common.DTO.ElementDefinition elementDefinition` — DTO to persist.
  - `CDP4Common.DTO.Thing container` — containing `Iteration`; written into the `Container` column.

```csharp
public virtual async Task<bool> WriteAsync(NpgsqlTransaction transaction, string partition, CDP4Common.DTO.ElementDefinition elementDefinition, CDP4Common.DTO.Thing container = null)
{
    var valueTypeDictionaryAdditions = new Dictionary<string, string>();
    var beforeWriteResult = await this.BeforeWriteAsync(transaction, partition, elementDefinition, container, valueTypeDictionaryAdditions);

    var beforeWrite = beforeWriteResult.Value;
    var isHandled = beforeWriteResult.IsHandled;

    if (!isHandled)
    {
        beforeWrite = beforeWrite && await base.WriteAsync(transaction, partition, elementDefinition, container);

        await using (var command = new NpgsqlCommand())
        {
            var sqlBuilder = new System.Text.StringBuilder();

            sqlBuilder.AppendFormat("INSERT INTO \"{0}\".\"ElementDefinition\"", partition);
            sqlBuilder.AppendFormat(" (\"Iid\", \"Container\")");
            sqlBuilder.AppendFormat(" VALUES (:iid, :container);");

            command.Parameters.Add("iid", NpgsqlDbType.Uuid).Value = elementDefinition.Iid;
            command.Parameters.Add("container", NpgsqlDbType.Uuid).Value = container.Iid;

            command.CommandText = sqlBuilder.ToString();
            command.Connection = transaction.Connection;
            command.Transaction = transaction;

            await command.ExecuteNonQueryAsync();
        }

        foreach (var item in elementDefinition.OrganizationalParticipant)
        {
            await this.AddOrganizationalParticipantAsync(transaction, partition, elementDefinition.Iid, item);
        }

        foreach (var item in elementDefinition.ReferencedElement)
        {
            await this.AddReferencedElementAsync(transaction, partition, elementDefinition.Iid, item);
        }
    }

    return await this.AfterWriteAsync(beforeWrite, transaction, partition, elementDefinition, container);
}
```

A few things worth noticing:

  - The hook is awaited, then the result struct is unpacked into two locals (`beforeWrite` and `isHandled`). This is the pattern that replaces the old `out bool isHandled` parameter.
  - The per-class INSERT here is intentionally tiny — only `Iid` and `Container`. Every `Name`, `ShortName`, `ModifiedOn`, etc. lives in the `ValueTypeDictionary` of the `ElementBase` (and `Thing`) base tables; those rows are inserted by `base.WriteAsync`.
  - Reference collections are persisted by iterating the DTO's collection properties and calling typed `AddXxxAsync` helpers (see "Collection properties" below).
  - Custom hstore keys can be injected by a supplemental `BeforeWriteAsync` override via `valueTypeDictionaryAdditions`; they will be merged into the `ValueTypeDictionary` of the parent table.

### UpdateAsync

The `Update` method UPDATEs existing data. As with `WriteAsync`, only the columns owned by the concrete class are written here — base-class columns are updated by walking up the chain.

```csharp
public virtual async Task<bool> UpdateAsync(NpgsqlTransaction transaction, string partition, CDP4Common.DTO.ElementDefinition elementDefinition, CDP4Common.DTO.Thing container = null)
{
    var valueTypeDictionaryAdditions = new Dictionary<string, string>();
    var beforeUpdateResult = await this.BeforeUpdateAsync(transaction, partition, elementDefinition, container, valueTypeDictionaryAdditions);

    var beforeUpdate = beforeUpdateResult.Value;
    var isHandled = beforeUpdateResult.IsHandled;

    if (!isHandled)
    {
        beforeUpdate = beforeUpdate && await base.UpdateAsync(transaction, partition, elementDefinition, container);

        await using (var command = new NpgsqlCommand())
        {
            var sqlBuilder = new System.Text.StringBuilder();
            sqlBuilder.AppendFormat("UPDATE \"{0}\".\"ElementDefinition\"", partition);
            sqlBuilder.AppendFormat(" SET \"Container\"");
            sqlBuilder.AppendFormat(" = :container");
            sqlBuilder.AppendFormat(" WHERE \"Iid\" = :iid;");

            command.Parameters.Add("iid", NpgsqlDbType.Uuid).Value = elementDefinition.Iid;
            command.Parameters.Add("container", NpgsqlDbType.Uuid).Value = container.Iid;

            command.CommandText = sqlBuilder.ToString();
            command.Connection = transaction.Connection;
            command.Transaction = transaction;

            await command.ExecuteNonQueryAsync();
        }
    }

    return await this.AfterUpdateAsync(beforeUpdate, transaction, partition, elementDefinition, container);
}
```

The only column updated at this level is `Container` — a re-parenting operation. Everything else (the scalar properties on `ElementBase`, the `Name`, `ShortName`, `ModifiedOn` keys in the `hstore`) is handled by `base.UpdateAsync`. Collection-property changes are not done here; they are routed through `AddToCollectionPropertyAsync` / `DeleteFromCollectionPropertyAsync` by the service layer.

### DeleteAsync

The `Delete` method DELETEs a row.

```csharp
public override async Task<bool> DeleteAsync(NpgsqlTransaction transaction, string partition, Guid iid)
{
    var beforeDeleteResult = await this.BeforeDeleteAsync(transaction, partition, iid);

    var beforeDelete = beforeDeleteResult.Value;
    var isHandled = beforeDeleteResult.IsHandled;

    if (!isHandled)
    {
        beforeDelete = beforeDelete && await base.DeleteAsync(transaction, partition, iid);
    }

    return await this.AfterDeleteAsync(beforeDelete, transaction, partition, iid);
}
```

Notice that the delete itself is delegated entirely to `base.DeleteAsync`. The chain terminates at `ThingDao`, which executes the actual `DELETE FROM "{partition}"."Thing" WHERE "Iid" = :iid;`. Foreign-key `ON DELETE CASCADE` constraints in the generated DDL handle the fan-out across per-class tables and link tables. Supplemental DAOs override `BeforeDeleteAsync` when they need cascades the schema cannot express (e.g. cleaning up rows in another partition).

### Collection properties

Many-side relationships are persisted in dedicated link tables named `{Class}_{Property}`. For `ElementDefinition.OrganizationalParticipant` the table is `ElementDefinition_OrganizationalParticipant`, written and removed by these typed helpers:

```csharp
public async Task<bool> AddOrganizationalParticipantAsync(NpgsqlTransaction transaction, string partition, Guid iid, Guid organizationalParticipant)
{
    await using (var command = new NpgsqlCommand())
    {
        var sqlBuilder = new System.Text.StringBuilder();
        sqlBuilder.AppendFormat("INSERT INTO \"{0}\".\"ElementDefinition_OrganizationalParticipant\"", partition);
        sqlBuilder.AppendFormat(" (\"ElementDefinition\", \"OrganizationalParticipant\")");
        sqlBuilder.Append(" VALUES (:elementDefinition, :organizationalParticipant);");

        command.Parameters.Add("elementDefinition", NpgsqlDbType.Uuid).Value = iid;
        command.Parameters.Add("organizationalParticipant", NpgsqlDbType.Uuid).Value = organizationalParticipant;

        command.CommandText = sqlBuilder.ToString();
        command.Connection = transaction.Connection;
        command.Transaction = transaction;

        return (await command.ExecuteNonQueryAsync()) > 0;
    }
}

public async Task<bool> DeleteOrganizationalParticipantAsync(NpgsqlTransaction transaction, string partition, Guid iid, Guid organizationalParticipant)
{
    await using (var command = new NpgsqlCommand())
    {
        var sqlBuilder = new System.Text.StringBuilder();
        sqlBuilder.AppendFormat("DELETE FROM \"{0}\".\"ElementDefinition_OrganizationalParticipant\"", partition);
        sqlBuilder.Append(" WHERE \"ElementDefinition\" = :elementDefinition");
        sqlBuilder.Append(" AND \"OrganizationalParticipant\" = :organizationalParticipant;");

        command.Parameters.Add("elementDefinition", NpgsqlDbType.Uuid).Value = iid;
        command.Parameters.Add("organizationalParticipant", NpgsqlDbType.Uuid).Value = organizationalParticipant;

        command.CommandText = sqlBuilder.ToString();
        command.Connection = transaction.Connection;
        command.Transaction = transaction;

        return (await command.ExecuteNonQueryAsync()) > 0;
    }
}
```

Two API shapes coexist for collection mutations:

  - **Typed helpers** like `AddOrganizationalParticipantAsync` / `DeleteOrganizationalParticipantAsync` — used by the generated `WriteAsync` / `UpdateAsync` themselves and by code that knows the property at compile time.
  - **Polymorphic entry points** `AddToCollectionPropertyAsync(transaction, partition, propertyName, iid, value)` and `DeleteFromCollectionPropertyAsync(...)` overridden on each generated DAO — used by service-layer code that receives the property name as a string (e.g. when applying a JSON PATCH from the [[REST API|ICD]]).

Ordered collections (e.g. `Iteration.Option`) add a `Sequence` column to the link table; their `Add…Async` helpers take a `CDP4Common.Types.OrderedItem` whose `K` is the sequence number and `V` is the target `Guid`.

### Supplemental DAO example

Supplemental partial classes under `CDP4Orm/Dao/Supplemental/` extend specific generated DAOs. The most common pattern is overriding a `Before…Async` hook to mutate `valueTypeDictionaryAdditions` and return `BooleanValueAndHandledResult.Default`, letting the generated SQL run normally afterwards. From `CDP4Orm/Dao/Supplemental/PersonDao.cs`:

```csharp
public new async Task<BooleanValueAndHandledResult> BeforeUpdateAsync(NpgsqlTransaction transaction, string partition, Thing thing, Thing container, Dictionary<string, string> valueTypeDictionaryAdditions)
{
    var person = (Person)thing;
    var isPasswordChangeRequest = person.Password.StartsWith(this.passwordChangeToken) && person.Password.EndsWith(this.passwordChangeToken);

    if (isPasswordChangeRequest)
    {
        this.ExtractPasswordFromTokenizedString(person);
        ApplyPasswordChange(person, valueTypeDictionaryAdditions);
    }
    else
    {
        // if password is not being changed, salt should be re-persisted
        await this.ExtractExistingSaltToValueDictionary(transaction, partition, person, valueTypeDictionaryAdditions);
    }

    return BooleanValueAndHandledResult.Default;
}
```

Two things to take from this example:

  - The hook does no SQL of its own — it pushes hashed-password and salt entries into `valueTypeDictionaryAdditions`, which the generated UPDATE merges into the `ValueTypeDictionary` `hstore` column on the `Person` row.
  - `BooleanValueAndHandledResult.Default` means `(Value: true, IsHandled: false)`, so the generated UPDATE still runs. To take full control of the SQL, return `new BooleanValueAndHandledResult(true, true)` and run an `NpgsqlCommand` against the supplied `transaction`.

Note that custom keys added via `valueTypeDictionaryAdditions` are not read back automatically: a custom DTO mapping is needed to surface them on the POCO/DTO. `MapToDto` only knows about the keys the generator produced.

### BaseDao helpers used by every DAO

Three protected helpers on `BaseDao` are worth knowing about when writing a supplemental DAO:

  - `IsDerived(Thing inspectObject, string propertyName)` (`CDP4Orm/Dao/BaseDao.cs:241-244`) — returns `true` when a property is derived (read-only) on the data model. Generated `Write`/`Update` methods consult this so derived properties are written as empty rather than persisted.
  - `MapJsonbToDto(NpgsqlDataReader reader)` (`CDP4Orm/Dao/BaseDao.cs:314-335`) — the cache-table counterpart to per-class `MapToDto`. Deserialises the `Jsonb` column with `JsonSerializer` and `.ToDto()`, then layers the `Actor` GUID from the second column.
  - `GetTransactionDateTimeAsync(NpgsqlTransaction transaction)` (`CDP4Orm/Dao/BaseDao.cs:293-307`) — returns server-clock time for the current transaction by calling the database function:

    ```csharp
    await using var command = new NpgsqlCommand("SELECT * FROM \"SiteDirectory\".\"get_transaction_time\"();",
        transaction.Connection,
        transaction);
    ```

    The result is cached per transaction so subsequent calls in the same request don't round-trip again. This is why the framework stamps `ModifiedOn` / `CreatedOn` from the database rather than `DateTime.UtcNow` on the application side — clients across the planet must agree on the same wall clock.

`ExecuteAndLogCommand` and `LogCommand` are the corresponding helpers for SQL tracing; every generated CRUD method uses one of them so an enabled debug log shows the exact SQL plus parameter values flowing past.
