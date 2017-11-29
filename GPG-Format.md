# GPG (Generic Property Graph) Format

 * There are several **graph databases** which handle property graph, such as Neo4j, Oracle PGX, GraphX, ...
 * Different graph databases use slightly different **property graph formats**.
 * We define **generic property graph** format which can be converted into various property graph formats.

## Specifications
 * A GPG file consists of lines that describe nodes and edges.
  * Each line describes one node or edge.
### Node lines
 * A node line must be in the following format.
 ```
  <node_id> <property1>:<value1> <property2>:<value2> ...
 ```
 * Here all elements are separated by space or tab, and surrounded by double quotes.
 * Each line can contain arbitrarily many properties.
 * The following is an example of a node line.
 ```
"http://dbpedia.org/resource/Akiko_Yano"         "type":"musician"      "label":"Akiko Yano" 
 ```
### Edge lines
 * An edge line has the same format as a node line except that
   the first two columns describe a source node and a destination node.
 ```
  <src_node_id> <dst_node_id> <property1>:<value1> <property2>:<value2> ...
 ```
 * The following is an example of a edge line.
 ```
"http://dbpedia.org/resource/Ahn_Daniel"        "http://dbpedia.org/resource/Changjo"    "type":"same_group"
  "label":"TEEN TOP"      "hometown":"http://dbpedia.org/resource/Seoul
 ```