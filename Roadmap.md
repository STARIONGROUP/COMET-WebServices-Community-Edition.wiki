## Roadmap

The following items are high level improvements to the CDP4-COMET Web Services that are planned to be implemented in the near future.

### .NET Core - Kestrel

Currently the COMET Web Services are implemented using the [[Nancy|https://nancy.org]] web framework version [[1.4.4|https://www.nuget.org/packages/Nancy/1.4.4]]. The CDP4 Web Services are [[hosted|https://github.com/NancyFx/Nancy/wiki/Hosting-Nancy-with-Nginx-on-Ubuntu]] on Ubuntu in combination with Mono and Nginx. 

In order to benefit from .NET Core (i.e. NET6/NET7/NET8) and the super fast [[Kestrel web server|https://docs.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel?tabs=aspnetcore2x&view=aspnetcore-3.1]] the CDP4-COMET Web Services will remove the dependency on [[Nancy|https://nancy.org]] and make use of the [[Carter|https://github.com/CarterCommunity/Carter]] framework. This is being implemented in issue https://github.com/RHEAGROUP/COMET-WebServices-Community-Edition/issues/104