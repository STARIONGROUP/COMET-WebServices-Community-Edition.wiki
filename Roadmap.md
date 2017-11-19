## Roadmap

The following items are high level improvements to the CDP4 Web Services that are planned to be implemented in the near future.

### .NET Core - Kestrel

Currently the CDP4 Web Services are implemented using the [[Nancy|https://nancy.org]] web framework version [[1.4.4|https://www.nuget.org/packages/Nancy/1.4.4]]. The CDP4 Web Services are [[hosted|https://github.com/NancyFx/Nancy/wiki/Hosting-Nancy-with-Nginx-on-Ubuntu]] on Ubuntu in combination with Mono and Nginx. The Nancy framework is being upgraded to .NET Core which brings many advantages such as the super fast [[Kestrel web server|https://docs.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel?tabs=aspnetcore2x]]. The CDP4 Web Services will be upgraded to .NET Core and Nancy version 2.0.0. The [[CDP4-SDK|http://sdk.cdp4.org/]] has been developed with this in mind with support for netstandard 1.6.

### PostgreSQL 10

The CDP4 Web Services make use of [[PostgreSQL|https://www.postgresql.org]] **version 9.6.6** to store the data. PostgreSQL version 10 has recently been released. The database will be migrated to **version 10**.