# R-Graph

We denote the graphs that represent SPARQL queries as r-graphs. These are directed graphs where operators and variables are represented by instances of (Apache Jena) ARQ's Blank Nodes; URIs are represented by ARQ's URI nodes; and literals are represented by ARQ's Literal Nodes.

This class contains a field that is an instance of ARQ's Graph.

These r-graphs are constructed in a bottom-up fashion. For instance, if we have a query:

`(union
     (bgp
        (triple ?x <father> ?parent) )
     (bgp
        (triple ?x <mother> ?parent) )
)
`

We first construct r-graphs for both BGPs. There's a constructor in the _RGraph_ class that takes a list of _Triples_. 

`public RGraph(List<Triple triples)`

This creates an empty graph, and then adds every triple in a reified manner. i.e. If we have a triple (:Alice,:knows,:Bob), we add (\_:b,:subject,:Alice), (\_:b,:predicate,:knows), and (\_:b,:object,:knows), where \_:b is a blank node.