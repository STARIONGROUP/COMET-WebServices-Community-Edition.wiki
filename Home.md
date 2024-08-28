## What is the CDP4-COMET-WebServices-Community-Edition

The CDP4-COMET is the [[Starion Group|https://www.stariongroup.eu]] Concurrent Design Solution that allows a team of engineers to perform Concurrent Design. Concurrent Design is a methodology that is applied to the design of complex multidisciplinary systems. Concurrent Design is a design approach in which all design disciplines and stakeholders are brought together to create an integrated design in a collaborative way of working. CDP4-COMET is used to collaboratively work on the design of a sytem. The design information is shared by means of a central repository that is the **single-source-of-truth**. The CDP4-COMET Web Services function as the **single-source-of-truth** where all the relevant design information is stored and shared between the stakeholders.

> The releases of the CDP4-COMET Web Services can be found [[here|https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/releases]] 

### ECSS-E-TM-10-25A

The CDP4-COMET Web services CE is an implementation of [[ECSS-E-TM-10-25A|http://ecss.nl/hbstms/ecss-e-tm-10-25a-engineering-design-model-data-exchange-cdf-20-october-2010/]] Annex A and Annex C. ECSS-E-TM-10-25A is a Technical Memorandum under the E-10 System engineering branch in the [[ECSS|http://ecss.nl/]] series of standards, handbooks and technical memoranda. **ECSS-E-TM-10-25 facilitates and promotes common data definitions and exchange among organisations, which are interested to collaborate on concurrent design, sharing analysis and design outputs and related reviews. This comprises a system decomposition up to equipment level and related standard lists of parameters and disciplines. Further it provides the starting point of the space system life cycle defining the parameter sets required to cover all project phases, although the present Technical Memorandum only addresses Phases 0, A and B1.**

More information about ECSS-E-TM-10-25A and how it is implemented in the CDP4-COMET can be found [[here|https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/wiki/ECSS-E-TM-10-25A]]

> NOTE: CDP4-COMET supports the ECSS-E-TM-10-25A JSON REST API, documented [[here|ICD]], as well as a highly performant [[MessagePack|https://msgpack.org/]] based protocol which is logically the same but serialed to performant binary format.

###  CDP4-COMET-SDK

The CDP4-COMET Web services CE is developed using the [[CDP4-COMET-SDK Community Edition|https://github.com/STARIONGROUP/COMET-SDK-Community-Edition]]. The SDK contains multiple libraries that are each packaged as a nuget and avaialble from [[nuget.org|https://www.nuget.org/packages?q=cdp4]]. The SDK is distributed with LGPL license.

### Deployment

The CDP4-COMET WebServices can be deployed bare metal on [[Linux|Ubuntu]], [[Windows|WindowsServer2019.md]] and MacOS or using [[Docker containers|Docker]]. Our preferred deployment mode is based on Docker Containers and Docker Compose. Please find the Docker images on [[Docker Hub|https://hub.docker.com/r/stariongroup/comet-webservices-community-edition]]


###  CDP4-COMET Web Services Enterprise Edition

[[Starion|https://www.stariongroup.eu]] also provides the [[CDP4 Web Services Enterprise Edition|CDP4 Web Services Enterprise Edition]] which comes with commercial support and more features.

## Community

  - [[COMET tag|https://stackoverflow.com/questions/tagged/CDP4-COMET]] on Stack Overflow for question / answers
  - [[CDP3 Youtubu introduction | https://www.youtube.com/watch?v=cV8y-H23mUQ&t=31s]] for an introduction to CDP3
  - [[Concurrent Design at ESA | https://www.youtube.com/watch?v=RkKtHclOf68]] Massimo Bandecchi speaks about the work being done in ESA's Concurrent Design Facility (CDF).

## Contributing

* [[CLA]]
* [[Getting the source code]]

## Other Links

* [[Starion Group|https://www.stariongroup.eu/services-solutions/system-engineering/concurrent-design/cdp4-comet/]]
* [[ECSS-E-TM-10-25 on Wikipedia|https://en.wikipedia.org/wiki/ECSS-E-TM-10-25A]]
* [[ESA CDF|http://www.esa.int/Our_Activities/Space_Engineering_Technology/CDF]]