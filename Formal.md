# Formal

### Overview
**Directed:** No<br>
<br>
**Source End**
* **Allowed Types:** All
* **Min. Cardinality:** 0
* **Max. Cardinality:** *
* **readOnly:** No restriction (default: False)

**Target End**
* **Allowed Types:** All
* **Min. Cardinality:** 0
* **Max. Cardinality:** *
* **readOnly:** No restriction (default: False)

**Binary Properties**
* **Reflexivity:** Undefined
* **Symmetry:** Undefined
* **Transitivity:** Undefined
* **Cyclicity:** Undefined

### Definition

The name Formal is short for Domain Comparative Formal Relation. This construct is used to represent relations that can be reduced to the comparison of the quality values that characterize the related individuals, like heavier-then, younger-then or cheaper-then.

Here are some examples in OntoUML:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/formal-examples.png)

To specify how the relation can be reduced, use an OCL derivation rule:

    context Person::lighter : Set(Person)
    derive : Person.allInstances()->select(x | self.weight > x.weight)

*Tip: Due to its ontological, the Formal relations have no constraints in OntoUML. Nonetheless, make sure the relation you are modeling is indeed a comparative one. Think about how to reduce the relation to a comparison between values and represent the necessary properties.*

### Usage Examples

**EX1:** Fragment from OntoEmerge, an ontology about Emergency Plans ([see more](http://www.menthor.net/ontoemerge.html)):

![](http://www.menthor.net/uploads/4/6/7/4/46744983/4197292_orig.png)
