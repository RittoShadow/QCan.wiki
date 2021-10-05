![QCan](http://qcan.dcc.uchile.cl/QCan/assets/images/qcanLogoSmall.png)

Welcome to the QCan wiki!

# QCan
Software for canonicalising SPARQL queries.

# Description
QCan is a free software for the canonicalisation of SPARQL queries.
This software works with queries under SPARQL ~~1.0~~ 1.1 syntax. 
Developed as part of a master's thesis. Extended as part of a doctorate.

# Paper(s)

An explanation of the algorithms used, and results of our experiments on monotone SPARQL queries can be found [here](https://aidanhogan.com/qcan/extended.pdf).

We are currently working on expanding the scope of the software. Our progress is described [here] (http://www.semantic-web-journal.net/content/semantics-and-canonicalisation-sparql-11)

# Using this software

Use Maven to compile the package:

> mvn clean package

The _EasyCanonicalisation_ class encapsulates the many algorithms used to canonicalise queries.

# Demo

Live demo [here](http://qcan.dcc.uchile.cl)

![Demo](http://qcan.dcc.uchile.cl/QCan/assets/images/qcanWeb.png)
