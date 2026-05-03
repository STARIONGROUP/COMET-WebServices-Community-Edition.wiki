## Introduction

The [CDP4-COMET-SDK](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition) is a collection of C# libraries that can be used to create Concurrent Design applications. The CDP4-COMET Web Services, the [CDP4-COMET Desktop Application](https://github.com/STARIONGROUP/COMET-IME-Community-Edition) and the [CDP4-COMET Web Application](https://github.com/STARIONGROUP/COMET-WEB-Community-Edition) all rely on these libraries for their implementation. The libraries are made available on [NuGet](https://www.nuget.org/packages?q=cdp4) under the [GNU LGPL v3](https://www.gnu.org/licenses/lgpl-3.0.html), so they can be used in both open-source and proprietary software. More information is available on the [CDP4-COMET-SDK wiki](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/wiki).

The CDP4-COMET-SDK contains the following libraries:

### CDP4Common

The CDP4Common library is a C# implementation of the CDP4-COMET UML master model. The CDP4-COMET UML master model is based on the ECSS-E-TM-10-25A Annex A UML master model and extends it with CDP4-COMET concepts to improve the use of ECSS-E-TM-10-25A Annex A for Concurrent Design of complex systems. The library contains both POCO and DTO implementations of the classes defined in the CDP4-COMET UML master model. The POCO classes are used when a full object graph is required. The DTOs are used when a full object graph is not required; references to other classes are represented by unique identifiers in the form of a GUID.

The CDP4Common library also includes a set of so-called MetaInfo classes. These classes provide information about the classes in the UML master model such as their properties, relationships to other classes, etc. They provide functionality similar to the C# reflection system, but with higher performance.

### CDP4Rules

The CDP4Rules library provides a mechanism for checking CDP4-COMET instances against defined **rules**. This rule-checking mechanism is used to verify the correctness of POCOs that cannot be verified based on the CDP4-COMET Master (UML) model alone (such as multiplicity, type information, etc.). Each rule has a code, description and default severity.

### CDP4RequirementsVerification

The CDP4RequirementsVerification library is used to perform requirements verification. ECSS-E-TM-10-25 contains concepts to record requirements and to verify whether a design meets those requirements; this library implements the verification logic.

### CDP4JsonSerializer

The CDP4JsonSerializer library is an optimized CDP4Common-specific JSON (de)serialization library used to serialize and deserialize the classes implemented in CDP4Common. The (de)serialization is built on top of `System.Text.Json` and operates on CDP4Common DTOs.

### CDP4MessagePackSerializer

The CDP4MessagePackSerializer library is an optimized CDP4Common-specific [MessagePack](https://msgpack.org/) (de)serialization library. It serializes and deserializes the same DTOs as CDP4JsonSerializer but to a compact binary format, which the Web Services can offer as a higher-performance alternative to JSON over the same REST API.

### CDP4Reporting

The CDP4Reporting library provides the building blocks for generating reports from CDP4-COMET engineering-model data. It contains data-collection, parameter-aggregation, dynamic-table-checking and report-script execution components used by reporting features in the desktop and web applications.

### CDP4Dal

The CDP4Dal library provides the basis to implement ECSS-E-TM-10-25A Annex C. Annex C specifies both the JSON REST API and the exchange file format. The CDP4Dal library contains the Assembler that creates a fully dereferenced object graph, a message bus to send events for consumption in applications that implement the MVVM design pattern, and the Session class that manages a connection to a datasource.

### CDP4DalCommon

The CDP4DalCommon library provides common classes that support the ECSS-E-TM-10-25 and CDP4-COMET protocol,  types and helpers shared across the various Data Access Layer implementations (file-based, REST, etc.).

### CDP4JsonFileDal

The CDP4JsonFileDal library is a C# library that implements ECSS-E-TM-10-25A Annex C.3, the JSON Exchange File Format. The format is a ZIP archive containing files that each hold one or more ECSS-E-TM-10-25 objects serialized as a JSON array of JSON objects. CDP4JsonFileDal can both read from and create such a ZIP archive. The ZIP archive is typically used to exchange complete models between organizations.

### CDP4ServicesDal

The CDP4ServicesDal library implements ECSS-E-TM-10-25A Annex C.2, the JSON REST API, including the CDP4-COMET extensions to it. These CDP4-COMET-specific items are pure extensions of ECSS-E-TM-10-25A. CDP4ServicesDal can only be used to communicate with a CDP4-COMET Services instance; dedicated HTTP headers are used to verify that the REST endpoint is indeed a CDP4-COMET Services instance.

### CDP4Web

The CDP4Web library provides helper classes that facilitate the use of CDP4ServicesDal from any client, handling cross-cutting concerns such as session management and authentication flows so that web and desktop clients do not have to reimplement them.

### CDP4ServicesMessaging

The CDP4ServicesMessaging library provides abstractions over [RabbitMQ](https://www.rabbitmq.com/) to support [AMQP](https://www.amqp.org/) messaging. It is used by the CDP4-COMET Web Services and clients that consume change notifications published by the broker referenced in the deployment [[Docker Compose|Docker]] file.
