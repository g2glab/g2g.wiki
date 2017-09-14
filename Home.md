* Example G2GML for relation between donors and mutations

```
PREFIX icgc: <http://icgc.link/vocab/>
PREFIX faldo: <http://biohackathon.org/resource/faldo>

nodes:
  donor:
    type:   S rdfs:type icgc:donor
    label:  S rdf:label O
    age:    S icgc:age O
    gender: S icgc:gender O
  mutation:
    type:   S rdfs:type icgc:mutation
    start_position:
      S faldo:region ?r . ?r faldo:begin ?b . ?b faldo:position O

edges:
  has_mutation (donor, mutation):
    ?det icgc:donor ?donor . ?det icgc:mutation ?mutation
```