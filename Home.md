**G2GML**: Semantic **G**raph (RDF) to Property **G**raph Mapping Language

### Project Goals
 * Specification of **[[generic property graph (GPG)|GPG Format]]** data format
 * Specification of **[[G2GML]]** which generates GPG data from RDF data
 * Prototype of **[[mapping engine|G2G Mapper]]** to interpret G2GML

![2017-10-23 12 26 20](https://user-images.githubusercontent.com/4862919/31871240-cd164908-b7ed-11e7-9cc9-17a3476ebf6c.jpg)

[[References]]

## GPG (Generic Property Graph) Format

 * There are several **graph databases** which handle property graph, such as Neo4j, Oracle PGX, GraphX, ...
 * Different graph databases use slightly different **property graph formats**.
 * We define **generic property graph** format which can be converted into various property graph formats.

## G2GML

 * G2GML uses **SPARQL-like syntax** since the users of G2GML should understand RDF.
 * G2GML also uses **yaml syntax** (not turtle) since it is easy readable and its parser is widely available.

## G2GML Engine

 1. interpret G2GML and generates SPARQL queries to retrieve data
 2. issues SPARQL queries against SPARQL endpoints and obtain data
 3. shapes the query results and outputs GPG format data

Specification:

 * retrieves nodes with no edges.
 * For nodes, **type** field is required, and other fields are optional.
