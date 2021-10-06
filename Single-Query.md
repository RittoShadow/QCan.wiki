# Single Query

This class encapsulates the steps of the algorithm used to canonicalise. There are two main constructors:

```
public SingleQuery(String q, boolean canon, boolean rewrite, boolean minimise, boolean pathNormalisation, boolean verbose)
```

This constructor takes the query as a String, and various booleans in order to customise the canonicalisation process:

* _canon_ To enable the canonical labeling.
* _rewrite_ To enable the rewriting of monotonic sub-queries into equivalent UCQs.
* _minimise_ To enable the leaning of BGPs and UCQs.
* _pathNormalisation_ To enable the normalisation of property paths. Still mostly experimental.
* _verbose_ To show intermediate results such as the structure of the r-graph during execution.

```
public SingleQuery(Op op) {
		this.op = op;
		parseQuery(op);
		canonicalise();
		buildQuery();
	}
```

_Op_ is the superclass of operators that compose the SPARQL Algebra provided by Jena. This constructor takes an _Op_ structure, while the canonical labeling, rewrite and minimisation steps are enabled by default.

The method _parseQuery_ constructs an r-graph that represents the input query. The class _RGraphBuilder_ (using the interface _OpVisitor_ provided by Jena) traverses the _Op_ structure in a bottom-up manner. In addition, if the rewrite is enabled, the _Op_ structure is first normalised by rewriting monotonic sub-queries into equivalent (U)CQs, filter expressions are pushed outside and rewritten when possible, etc. Most of the rewriting rules are described in the work of Schmidt et al. (available [here](https://arxiv.org/abs/0812.3788)). The result of this is an _RGraph_ object corresponding to the input query.

Following this, and assuming either the canonical labeling or leaning are enabled, the canonicalise method calls the _RGraph_ method _getCanonicalForm_ which computes a new _RGraph_ that represents the canonical form of the original query.

Finally, the _buildQuery_ method creates a _QueryBuilder_ object that takes the canonical _RGraph_ and computes the Op structure of the query. Subsequently, we use Jena's native methods to transform the _Op_ structure into a _Query_ structure, and then finally a _String_.