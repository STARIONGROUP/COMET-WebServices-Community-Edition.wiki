# CDP4&reg; Web Services Design

## SOLID

The CDP4&reg; Web Services have been designed to provide the performance that is required by users. At the same time the design of the  CDP4&reg; Web Services is based on [SOLID](https://en.wikipedia.org/wiki/SOLID) principles.

Similar to the CDP4-SDK and CDP4-IME, the CDP4 development team makes use of code-generation for the development of the CDP4 Services. This speeds up the development of the application and makes sure the applicaiton is compliant with ECSS-E-TM-10-25 Annex A and the CDP4 Data Model.

The classess that are code generated are generated as `partial` classess, which allows hand-coding algorithms in other code files that do not lend themselves to code-generation.

> Dependeny injection is at the heart of the application, where we rely on [Autofac](https://autofac.org/) to perform (primarily) property injection.

# CDP4&reg; Web Services Solution

The CDP4&reg; Web Services soltuion contains the following projects:

  * CDP4Orm
  * CDP4WebServices.API
  * CDP4Authentication
  * CDP4DatabaseAuthentication
  * CDP4WebServer

## CDP4Orm

The CDP4Orm project contains the classess and business logic that perform all [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) operations on the [[CDP4&reg; Database|Database]].

For each class in the CDP4&reg; Data Model a `Dao` class is generated. The `Dao` classess follow the inheritance of the classess in the CDP4 Data Model. The generated `Dao` classes can be found in the _AutoGenDao_ folder.

Each generated `Dao` class is responsible for performing the Read, Write, Update and Delete operation, where the Read operations are only available for **concrete** classes and not for **abstract** classes. The `Doa` classess map to tables in the [[CDP4&reg; Database|Database]] and basicaly map CDP4&reg; DTO's to tables and link-tables in the database.

The database design is such that for each class in the CDP4&reg; Data Model a table exists that is responsible for the persistence of the value and reference properties. This includes tables for **abstract** classes. Hence, for each write, update and delete operation the write, update and delete operation of the base class is invoked as well, concluding at the [ThingDao](https://github.com/RHEAGROUP/CDP4-WebServices-Community-Edition/blob/development/CDP4Orm/AutoGenDao/ThingDao.cs) class.

The `ThingDao` class, which represents the `Thing` class from the CDP4&reg; Data Model, itself derives from the [BaseDao](https://github.com/RHEAGROUP/CDP4-WebServices-Community-Edition/blob/master/CDP4Orm/Dao/Supplemental/BaseDao.cs) class. The `BaseDao` class provides virtual methods that allow to _inject_ code that is exexuted before or after any Update, Delete and Write operation. These methods can be implemented (override) with hand-written code in the `Dao\Supplemental` folder by creating a partial class file that corresponds to the class that needs an implementation of any of the `before\after` methods.

The structure of the ORM Dao classess is further explained [[here|ORM-Dao]].

> The CDP4Orm also provides the capability to migrate data between different versions of the CDP4. The migration engine documenation can be found [[here|Migrations]].

## CDP4WebServices.API

> More information coming soon

## CDP4Authentication

> More information coming soon

## CDP4DatabaseAuthentication

> More information coming soon

## CDP4WebServer

> More information coming soon