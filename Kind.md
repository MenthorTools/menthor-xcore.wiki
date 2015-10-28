# Kind

### Overview
**Provides Identity:** No<br>
**Identity Principle:** Single<br>
**Rigidity:** Anti-rigid<br>
**Dependency:** Relationally Dependent<br>
**Allowed Supertypes:** «Kind», «SubKind», «Quantity», «Collective», «Relator», «Phase», «Role», «RoleMixin»<br>
**Allowed Subtypes:** «Role»<br>
**Allowed Associations*:** All but «Structuration»<br>

### Definition
A **«Kind»** is construct you are going to use in most of your models. It is used to represent **rigid** concepts that provide an **identity principle** for their instances and do not require a **relational dependency**. 

Let's see some examples:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/kind-examples.png)

### Usage constraints

**R1:** A «Kind» cannot have another identity provider («Kind», «Collective», «Quantity», «Relator», «Mode» and «Quantity») as its direct or indirect super-type. Because of this rule, the following usages are not allowed:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/kind-forbidden-1.png)

**R2:** A «Kind» cannot have types that inherit identity («Subkind», «Role» and «Phase») as its direct or indirect super-type. Therefore, the following is not allowed:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/kind-forbidden-2.png)

### Common questions: 

**Q1:** If a «Kind» is relationally independent, does that mean we cannot define relations for theses types?<br>
**A1:** No! When we say that a «Kind» is relationally independent, we mean that it does not necessarily require a relation to be defined, like a «Role» does. Here is an example in which a «Kind» has a dependency.

![](http://www.menthor.net/uploads/4/6/7/4/46744983/8851946_orig.png)

This example was extracted from the Software Requirements Reference Ontology (SRRO). Click [here](http://www.menthor.net/srro.html) to take a look at it.

### Usage Examples

**EX1:** Fragment from the Configuration Management Task Ontology ([see more](http://www.menthor.net/cmto.html)):

![](http://www.menthor.net/uploads/4/6/7/4/46744983/3330820_orig.png)

**EX2:** Fragment from the OntoUML Org Ontology (O3) ([see more](http://www.menthor.net/o3.html)):

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/kind_example_o3.png)