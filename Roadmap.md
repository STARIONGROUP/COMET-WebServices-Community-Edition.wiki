## Roadmap

The following items are high level improvements to the CDP4 Web Services that are planned to be implemented in the near future.

### .NET Core - Kestrel

Currently the CDP4 Web Services are implemented using the [[Nancy|https://nancy.org]] web framework version [[1.4.4|https://www.nuget.org/packages/Nancy/1.4.4]]. The CDP4 Web Services are [[hosted|https://github.com/NancyFx/Nancy/wiki/Hosting-Nancy-with-Nginx-on-Ubuntu]] on Ubuntu in combination with Mono and Nginx. 

In order to benefit from .NET Core (preferably version 3.1) and the super fast [[Kestrel web server|https://docs.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel?tabs=aspnetcore2x&view=aspnetcore-3.1]] an investigation is ongoing to either upgrade to Nancy version 2.0.0 or to replace Nancy with ASP.NET Core 3.1.

### PostgreSQL 12

The CDP4 Web Services make use of [[PostgreSQL|https://www.postgresql.org]] **version 9.6.x** to store the data. PostgreSQL version 12 is available. The code has been updated to be compatible with versions higher than 9.6 and preliminary tests have shown the CDP4 now to work with version 10, 11 and 12. Thorough testing is planned and we expect the next release of the CDP4 Services to be with PostgreSQL 12.