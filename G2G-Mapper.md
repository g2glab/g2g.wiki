[[Home]] >>

 1. interpret G2GML and generates SPARQL queries to retrieve data
 2. issues SPARQL queries against SPARQL endpoints and obtain data
 3. shapes the query results and outputs GPG format data
 4. (optional) translate GPG data into specific formats for graph databases

## Usage

    $ node g2gml_mapper.js <pgp|neo|pgx>
      <endpoint_url> <input_g2g_mapping> <output_file_prefix>

## Example

Create a PGP file.

    $ node g2gml_mapper.js pgp \
      http://ja.dbpedia.org/sparql examples/musician.g2g output/musician

### Neo4j

Create Neo4j style nodes/edges files.

    $ node g2gml_mapper.js neo \
      http://ja.dbpedia.org/sparql examples/musician.g2g output/musician

Remove an existing Neo4j database files.

    $ rm -r ~/work/neo4j-community-3.3.1/data/databases/graph.db

Import data from nodes/edges files.

    $ $NEO4J_DIR/bin/neo4j-import \
      --into $NEO4J_DIR/data/databases/graph.db \
      --nodes output/musician.neo.nodes --relationships output/musician.neo.edges

Start Neo4j console and access its browser ( http://localhost:7474/browser/ ).

    $ $NEO4J_DIR/bin/neo4j console

### PGX

Create PGX style nodes/edges files.

    $ node g2gml_mapper.js pgx \
      http://ja.dbpedia.org/sparql examples/musician.g2g output/musician

Run PGX console and load the data.

    $ $PGX_DIR/bin/pgx
    pgx> G = session.readGraphWithProperties("output/musician.pgx.json")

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




