# G2GML

Semantic **G**raph (RDF) to Property **G**raph Mapping Language

### Project Goals
 * Specification of **generic property graph (GPG)** data format
 * Specification of **G2GML** which generates GPG data from RDF data
 * Prototype of **mapping engine** to interpret G2GML

[[References]]

## GPG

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
