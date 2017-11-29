 1. interpret G2GML and generates SPARQL queries to retrieve data
 2. issues SPARQL queries against SPARQL endpoints and obtain data
 3. shapes the query results and outputs GPG format data
 4. (optional) translate GPG data into specific formats for graph databases
## Specification

```
$ node g2gml_mapper.js <pgp|neo|pgx>
  <endpoint_url> <input_g2g_mapping> <output_file_prefix>
```

 * retrieves nodes with no edges.
 * For nodes, **type** field is required, and other fields are optional.

## Internal

g2gml_mapper.js is composed of the following scripts.

 * g2gml_to_sparql.js
 * client.js
 * gpg_to_pgx.sh

Example:

```
node g2gml_to_sparql.js examples/donar_mutation.g2g output/test

node client.js output/test_nodes.sql output/nodes.tsv
node client.js output/test_edges.sql output/edges.tsv

sh gpg_to_pgx.sh icgc
```




