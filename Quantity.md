# Quantity

### Overview
**Provides Identity:** Yes<br>
**Identity Principle:** Single<br>
**Rigidity:** Rigid<br>
**Dependency:** Optional<br>
**Allowed Supertypes:** «Category», «Mixin»<br>
**Allowed Subtypes:** «Subkind», «Role», «Phase»<br>
**Forbidden Associations:** «SubCollectionOf», «MemberOf», «ComponentOf», «Derivation» and «Structuration»<br>
**Abstract:** No restriction (default: false)<br>

### Definition
The **«Quantity»** construct is used to represent **rigid** concepts that provide an **identity principle** for their instances. A «Quantity» represent uncountable things, like Water, Clay, or Beer. It represents a maximally topologically connected amount of matter. Quantities only have other quantities as parts (see the [SubQuantityOf]() relation for more details about members of collections). 

Here are some examples:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/quantity-examples.png)

An easy way to decide whether a concept is a quantity or not, as yourself this: if you physically divide an instance of 'x' in two parts, are the resulting individuals two new instances of x? What if you divide another 5 or 10 times? If the answer is always yes, 'x' is a Quantity. To exemplify, let's think about an pile of sand. If you divide the pile in two, you now have to new piles of sand, right? What if you do that again for each remaining part? We would have 4 piles of sand.

![](https://upload.wikimedia.org/wikipedia/commons/3/3a/Tannin_heap.jpeg)

As the other identity provider stereotypes (Kind, Collective, Relator and Mode), a Quality can be specialized by subkinds, phases and roles, as well as generalized by mixins and categories.

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/quantity-application-1.png)

Be careful not to confuse Quantities and Qualities.

### Constraints
**C1:** A «Quantity» cannot have an identity provider («Kind», «Collective», «Quantity», «Relator», «Mode» and «Quantity») as its direct or indirect super-type. 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/quantity-forbidden-1.png)

**C2:** A «Quantity» cannot have types that inherit identity («Subkind», «Role» and «Phase») as its direct or indirect super-types.

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/quantity-forbidden-2.png)

**C3:** A «Quantity» cannot have types that aggregate individuals with different identity principles  («Category», «RoleMixin» and «Mixin») as its direct or indirect subtypes. 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/quantity-forbidden-4.png)

**C4:** As a rigid type, a «Quantity» cannot have any anti-rigid type («Role», «RoleMixin» and «Phase») as its direct or indirect super-type. 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/quantity-forbidden-3.png)

### Examples

**EX1:** Fragment from the a conceptual model about the human genome ([see more](http://www.menthor.net/cshg.html)):

![](http://www.menthor.net/uploads/4/6/7/4/46744983/8075130_orig.png)

**EX2:** Fragment from the OntoUML Org Ontology (O3) ([see more](http://www.menthor.net/o3.html)):

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/kind_example_o3.png)