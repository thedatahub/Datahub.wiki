The Datahub is an open source records aggregator which enables cultural organisations to share metadata, information and knowledge about their collections on the Web using open, standardised exchange formats and protocols.

## Key Features

* Easy ingest of metadata via a REST based web service (API).
* An OAI-PMH endpoint that enables standardised harvesting.
* Schema validation during ingest.
* Support for standardised formats like LIDO and Dublin Core.
* Fine grained access control through OAuth.

## Business case

Many existing solutions support publishing of metadata on the Web in a machine-readable format. Software vendors and service providers often develop such functionality as an integrated part of a larger product or on-line service. However, such solutions often come with many trade offs and compromises. Off the shelf software or cloud-based services are generally a one-size-fits all. Tailoring them towards specific business needs often turns out to be a hidden cost. Third party business models raise the bar for organisations to control how, when and where they can publish their data. 

Often, sharing records between databases and consumers is relegated towards all too brittle technical solutions that are very hard and expensive to maintain.

**Publishing information via open, standardised formats and protocols should be a first-class citizen in your digital strategy.** 

The Datahub is an open source, standalone application that is specifically build towards this goal.

The application sits between the source(s) of your data - collection registrations systems, cataloguing systems, records management systems,... - and consumers such as researchers, students, artists, product designers, data scientists, policy makers,... The Datahub hides the complexity of an IT architecture and provides a single endpoint for these consumers as a set of standards compliant web services.

The Datahub is a database driven, web based application that enables these three basic functions:

* The **ingest** of metadata records in standard compliant formats.
* The **persistent storage** of those records in an internal database.
* The **dissemination** of those records via a REST based web service and an OAI-PMH endpoint.

## Target audience

The Datahub is primarily geared towards organisations and individuals that work with cultural collection information in the GLAM (Galleries, Libraries, Archives Museums) space.

Cultural organisations may decide to adopt the application as an on line platform to publish their own metadata. Organisations may also act as a third party aggregator to other cultural organisations and use the Datahub to create a shared publishing solution.

## Out of scope

Datahub is entirely geared towards publishing metadata. The application doesn't implement this functionality:

* Fine grained records management (extensive grouping, hierarchies, etc.).
* Editing ingested records on a field level.
* Transforming the data structure of ingested records (i.e via XSLT stylesheets).


