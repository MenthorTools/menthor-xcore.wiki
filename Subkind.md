# Subkind

A **«Subkind»** is a construct used to represent **rigid** specializations of identity providers («Kind», «Collective», «Quantity», «Relator», «Mode» and «Quantity»). By default, its usage do not require a **relational dependency**.

Let's see some examples:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/subkind-examples.png)

### Usage constraints

**R1:** A «Subkind» must **always** have exactly one identity provider («Kind», «Collective», «Quantity», «Relator», «Mode», «Quantity») as an ancestor (a direct or indirect super-type). Therefore, our examples in the first figure should be modelled as:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/subkind-application-1.png)

**R2:** Because it is a rigid type, a «Subkind» cannot have an anti-rigid type («Role», «Phase», «RoleMixin») as an ancestor. Therefore, the following fragments would not be allowed:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/subkind-forbidden-2.png)

**R3:** Since every instance of a «Subkind» follows the same identity principle, a «Subkind» cannot have an mixin type («Category», «Mixin», «RoleMixin») as a descendant, i.e., a direct or indirect subtype. Fragments like the ones below are not allowed:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/subkind-forbidden-3.png)


### Common questions: 

**Q1:** If a «Kind» is relationally independent, does that mean we cannot define relations for theses types?<br>
**A1:** No! When we say that a «Kind» is relationally independent, we mean that it does not necessarily require a relation to be defined, like a «Role» does. Here is an example in which a «Kind» has a dependency.

![](http://www.menthor.net/uploads/4/6/7/4/46744983/8851946_orig.png)

This example was extracted from the Software Requirements Reference Ontology (SRRO). Click [here](http://www.menthor.net/srro.html) to take a look at it.


### Usage Examples

Fragment from the Configuration Management Task Ontology ([see more](http://www.menthor.net/cmto.html)):

![](http://www.menthor.net/uploads/4/6/7/4/46744983/3330820_orig.png)

Fragment from the OntoUML Org Ontology (O3) ([see more](http://www.menthor.net/o3.html)):

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/kind_example_o3.png)

Fragment from 