# Kind

A **«Kind»** is construct you are going to use in most of your models. It is used to represent **rigid** concepts that provide an **identity principle** for their instances and do not require a **relational dependency**. 

Let's see some examples:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/kind-examples.png)

Rules for using kinds:

1) A «Kind» cannot have another «Kind» as its super-type, directly or indirectly. 

Because of that rule, the following usages are not allowed:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/kind-forbidden-1.png)

Common questions: 

**Q1:** If a «Kind» is relationally independent, does that mean we cannot define relations for theses types?
**A1:** No! When we say that a «Kind» is relationally independent, we mean that it does not necessarily require a relation to be defined, like a «Role» does. Here is an example in which a «Kind» has a dependency.

![](http://www.menthor.net/uploads/4/6/7/4/46744983/8851946_orig.png)

This example was extracted from the Software Requirements Reference Ontology (SRRO). Click [here](http://www.menthor.net/srro.html) to take a look at it.

Usage of the «Kind» stereotype in real models:

