
## People

    $ node g2g.js pg examples/people.g2g examples/ttl/people.ttl

## Musicians

    G = session.readGraphWithProperties("output/musician.json")

あるミュージシャンのコラボレーター

    G.queryPgql(" \
      SELECT n.label, r.label, r.hometown, m.label WHERE (n)-[r]->(m), n.label='リンジー・バッキンガム' \
    ").print(10)

コラボレーターのコラボレーターが取得できるケース

    G.queryPgql(" \
      SELECT n1.label, e1.label, n2.label, e2.label, n3.label \
      WHERE (n1)-[e1]->(n2)-[e2]->(n3), n1!=n3, e1.label!=e2.label, \
      n1.label!='', e1.label!='', n2.label!='', e2.label!='', n3.label!=''\
    ").getResults()

## Graphviz
g2g.jsでdotファイルを出力してからgraphviz(dot)コマンドでpng化

    $ node g2g.js dot examples/people.g2g examples/ttl/people.ttl 
    $ dot -Tpng < output/people/people.dot > people.png