# Single Query

This class encapsulates the steps of the algorithm used to canonicalise.

```
public SingleQuery(Op op) {
		this.op = op;
		parseQuery(op);
		canonicalise();
		buildQuery();
	}
```

Op is the superclass of operators that compose the SPARQL Algebra provided by Jena.

The method parseQuery  