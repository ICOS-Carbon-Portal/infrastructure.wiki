## Requirements, design principles, technology choices

Requirements formulated (mostly) during the concept stage (before 2015):

- tampering-resistant traceability of data products to raw data
- long-term preservation: data are stored (backed up to) in external trusted repository
- "online data shop" concept: searching for data, previewing, adding to "data cart", downloading
- the data files must be citeable
- data downloads and citations should be counted
- the Web services should be useable by machines as well as human users
- CP should provide single sign-on functionality for all the Web services

Design choices that emerged during implementation (by 2016):

- data objects are immutable, their identifiers are based on content and permit integrity control by design
- RDF stack chosen for metadata, due to its purpose of representing machine-interpretable knowledge on the Web
- all the metadata changes are logged as RDF statement assertions/retractions
- the APIs are built on HTTP
- write operations during data upload are idempotent (can be repeated without extra effects)
- operations on data during upload are parallelized by cloning the data stream and sending it to several targets (file storage, parsing/ingestion, backup in a remote repository, integrity control, byte count), and upload succeeds only if all the operations succeed
- authorization is handled individually by each service, authentication is handled centrally by a dedicated service

Technology choices

- back end: JVM + Scala
- HTTP: reverse-proxy: NGINX; middleware, data streaming: Akka
- RDF/SPARQL: RDF4J + custom-built index to speed up specific SPARQL patterns
- databases: PostgreSQL for RDF changelogs, data download logs; MongoDB for user profiles, Web service usage logs
- front end: Typescript, ScalaJS, Javascript, ReactJS/Redux
- build tools, back end: SBT, front end: Gulp, Webpack
- deployment automation: Ansible, SBT plugins
- server OS: Ubuntu Linux, containerization: Docker, LXD
- Jupyter notebooks, Python utility library for ICOS (meta-)data access


## Data object metadata

### Data object definition

![Data object](https://raw.githubusercontent.com/ICOS-Carbon-Portal/meta/master/docs/dataObject.svg)

### Basic metadata

![Data object basic meta](https://raw.githubusercontent.com/ICOS-Carbon-Portal/meta/master/docs/dataObjectBasicMeta.svg)

### Provenance

![PROV-O for ICOS](https://raw.githubusercontent.com/ICOS-Carbon-Portal/meta/master/docs/dataObjProvenance.svg)

### Research station metadata

![Stations/organizations, people, roles](https://raw.githubusercontent.com/ICOS-Carbon-Portal/meta/master/docs/orgOntoIcos.svg)

### Data object specification (data type)

![Data object spec](https://raw.githubusercontent.com/ICOS-Carbon-Portal/meta/master/docs/dataObjectSpec.svg)

## Core services

### Metadata server services

![Metadata server](https://static.icos-cp.eu/share/slides/architecture/metaservices.png?)

### Data server services

![Data server](https://static.icos-cp.eu/share/slides/architecture/dataServices.png?)

### Data upload process

![Data upload](https://raw.githubusercontent.com/ICOS-Carbon-Portal/meta/master/docs/infoFlow.svg)

### Metadata flow and ingestion

![Intra-ICOS metadata flow](https://raw.githubusercontent.com/ICOS-Carbon-Portal/meta/master/docs/metaFlow.svg)

### Logging of data object downloads and portal usage

![Usage logging architecture](https://raw.githubusercontent.com/wiki/ICOS-Carbon-Portal/infrastructure/usageLogging.svg)

## Authentication, single sign-on

### Overview

![Single sign-on](https://raw.githubusercontent.com/ICOS-Carbon-Portal/cpauth/master/docs/sso.svg)

### Carbon Portal owned services

![Authentication, own services](https://raw.githubusercontent.com/ICOS-Carbon-Portal/cpauth/master/docs/ssoFlowOwnService.svg)

### Third-party service authentication integration

![Authentication integration](https://raw.githubusercontent.com/ICOS-Carbon-Portal/cpauth/master/docs/ssoFlowThirdPartyService.svg)


