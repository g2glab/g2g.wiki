 1. interpret G2GML and generates SPARQL queries to retrieve data
 2. issues SPARQL queries against SPARQL endpoints and obtain data
 3. shapes the query results and outputs GPG format data
 4. (optional) translate GPG data into specific formats for graph databases
## Usage

```
$ node g2gml_mapper.js <pgp|neo|pgx>
    <endpoint_url> <input_g2g_mapping> <output_file_prefix>
```

## Example

```
$ node g2gml_mapper.js pgx 
    http://dbpedia.org/sparql examples/musician.g2g musician
```

## Internal

g2gml_mapper.js uses the following scripts. 
 * g2g_to_gpg.js (also externally available)
  * g2g_to_sparql.js
  * sparql_client.js
  * tsv_to_gpg.js
 * gpg_to_pgx.js (also externally available)

Example:

```
node g2g_to_gpg.js examples/musicians.g2g http://dbpedia.org/sparql musician.gpg 

node gpg2pgx.js musician.gpg musician
```




