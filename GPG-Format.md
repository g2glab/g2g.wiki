GPG (Generic Property Graph) Format

 * There are several **graph databases** which handle property graph, such as Neo4j, Oracle PGX, GraphX, ...
 * Different graph databases use slightly different **property graph formats**.
 * We define **generic property graph** format which can be converted into various property graph formats.

## Specifications

 * Node
     * id
     * type
     * label
 * Edge
     * id
     * source node id
     * target node id
     * type
     * label
