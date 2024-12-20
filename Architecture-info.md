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

In general, the border between data and metadata depends on context or point of view. For Carbon Portal, the separation is simple: the data object data is the sequence of bytes that constitute it. Everything else is metadata, including the file name and file size in bytes. Carbon Portal data objects, document objects and collections are designed to be immutable and identified by 24-character prefix of SHA-256 hashsum of the contents. (In the case of collections, the content being hashed is alphabetically sorted list of the ids of their members).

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

Core serices include data server, metadata server, authentication server, their databases, back end APIs and front end applications. All the servers are written in Scala, are using Akka HTTP for the web APIs and Akka streams for data streaming.

The core services are designed to potentially represent more than one environmental research infrastructure in the same deployment (sort of multi-tenant operation). In the code of the services, this has a consequence of ubiquitous Scala given/using instances of type `ENVRI`. At the time of this writing, our main production instance is co-hosting data repository for ICOS and SITES, we have a separate deployment for ICOS Cities (sharing the cpauth service with ICOS and SITES), and a separate staging environment deployment where all the three repositories co-exist for testing purposes. The choice of ENVRYs is performed by the services based on the base URL they are accessed through. Throught the documentation, most often the ICOS URL examples are used. The list of service base URLs for all supported ENVRYs can be found in our [icoscp_core Python library source](https://github.com/ICOS-Carbon-Portal/data/blob/master/src/main/python/icoscp_core/src/icoscp_core/envri.py ).

### Metadata server services

Metadata server is backed by RDF4J triple store, embedded in the meta server (i.e. used as a set of libraries, not as a standalone database). Users are permitted to read all RDF metadata through a [SPARQL endpoint](https://github.com/ICOS-Carbon-Portal/meta/tree/master?tab=readme-ov-file#sparql), but explicit RDF writing is not allowed, at least not to regular users. Instead, a number of specialized HTTP APIs are exposed for metadata writing:
 - data-/document object [metadata upload](https://github.com/ICOS-Carbon-Portal/meta/tree/master?tab=readme-ov-file#registering-the-metadata-package) and collection creation (accepts well-defined JSON payloads and writes RDF triples representing the objects and collections)
 - the [API](https://github.com/ICOS-Carbon-Portal/meta/blob/master/src/main/scala/se/lu/nateko/cp/meta/routes/MetadataEntryRouting.scala) used by the metadata entry services (converts atomic metadata edits to triple insertions and retractions)
 - [the administrative API](https://github.com/ICOS-Carbon-Portal/meta/tree/master?tab=readme-ov-file#administrative-api-for-rdf-updates) for strictly internal use by the Carbon Portal staff (accepts a SPARQL CONSTRUCT query that produces the triples to be added or removed); can be used for batch metadata updates or for purging data objects.
 - the API of the [ICOS station labeling service](https://meta.icos-cp.eu/labeling/)

Internally in a triple store, the RDF statements belong to a number (usually one) of contexts identified by URIs. These contexts are also called RDF graphs, and are a way to partition the triples. When querying with SPARQL, it is possible to scope the query to only one or more RDF graphs.

In the metadata server code, read and write access to the RDF is done through an API called `InstanceServer`. It bundles one RDF graph for writing to and a number of RDF graphs for reading from. The three abovementioned APIs for indirect RDF writing tend to select one of the `InstanceServer`s to write to:
 - data objects are written to an `InstanceServer` defined per ENVRI per object format (the latter being a property of a data type, which every data object has)
 - documents and collections are written to their own `InstanceServer`s (per ENVRI)
 - metadata entry apps are always scoped to exactly one `InstanceServer` and have actually given `InstanceServer` their name: these apps are configured/driven by OWL ontologies, and their purpose is to create and edit OWL instances (hence the name `InstanceServer`)
 - the administrative metadata update API mandates a choice of an `InstanceServer` to modify as a part of the URL used to call it (however, the SPARQL CONSTRUCT query producing the changes can access all RDF graphs for reading).

Available `InstanceServer`s are configured in `application.conf`. The writable RDF graph of an `InstanceServer` can be populated during startup through a configurable ingestion process (there are various types of sources to ingest from). All the RDF changes applied through an `InstanceServer` may be configured to be tracked in an RDF log stored in a dedicated Postgres database. In practice, all the valuable RDF metadata (that is not injected into the triple store at startup) are stored in the RDF logs of various `InstanceServer`s. More precisely, the RDF logs store the history of changes, which enables one to reconstruct the latest state of the RDF by replaying the history of the changes.

![Metadata server](https://static.icos-cp.eu/share/slides/architecture/metaservices.png?)

### Data server services

![Data server](https://static.icos-cp.eu/share/slides/architecture/dataServices.png?)

### Data upload process

![Data upload](https://raw.githubusercontent.com/ICOS-Carbon-Portal/meta/master/docs/infoFlow.svg)

### Metadata flow and ingestion

ICOS works with three data themes (atmosphere, ecosystem, ocean) managed by respective thematic centers. Each thematic center represents a different scientific community and therefore has a different "metadata picture of the world". Nevertheless each of the thematic centers desires to be the source of truth about their respective stations, instruments, manufacturers, people and roles, and organizations. The purpose of the metadata flow machinery is to continuously import metadata updates from all the thematic centers, and unify the metadata for ICOS.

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


