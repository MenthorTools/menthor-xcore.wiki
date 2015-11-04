# RoleMixin

### Overview
**Provides Identity:** No<br>
**Identity Principle:** Multiple<br>
**Rigidity:** Anti-Rigid<br>
**Dependency:** Mandatory<br>
**Allowed Supertypes:** «RoleMixin», «Mixin»<br>
**Allowed Subtypes:** «Role»<br>
**Forbidden Associations:** «Structuration»<br>
**Abstract:** True<br>


### Definition
A **«RoleMixin»** is the equivalent of «Role» for types that aggregate instances with **different identity principles**. A class stereotyped as «RoleMixin» is also an **anti-rigid** type whose instantiation depends on a **relational** property. 

Here are some examples:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/rolemixin-examples.png)

RoleMixins usually occur in one of the two patterns:

**Pattern 1:** RoleMixin defined by roles

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/rolemixin-application-1.png)

**Pattern 2:** RoleMixin as a role of a Category

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/rolemixin-application-2.png)

The second pattern is a more concise form of the first. They are semantically equivalent.

### Constraints

**C1:** A «RoleMixin» is always abstract. Notice that abstract classes are represented with an *italic* label.

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/rolemixin-application-3.png)

**C2:** A «RoleMixin» aggregate individuals that follow different identity principles, therefore it may not have as ancestor the following constructs: «Kind», «Quantity», «Collective», «Subkind», «Role», «Phase», «Relator», «Mode», «Quality». 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/rolemixin-forbidden-2.png)

**C3:** A «RoleMixin» is a anti-rigid construct, therefore it cannot have as descendent any rigid or semi-rigid type, as: «Kind», «Quantity», «Collective», «Subkind», «Category», «Mixin», «Relator», «Mode», «Quality».

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/rolemixin-forbidden-1.png)

### Examples

**EX1:** Fragment of the OntoUML Org Ontology (O3) ([see more](http://www.menthor.net/o3.html)):

![](http://www.menthor.net/uploads/4/6/7/4/46744983/8432288_orig.png)

**EX2:** Fragment of a conceptual model about Brazilian Public Tenders ([see more](http://www.menthor.net/public-tenders.html)):

![](http://www.menthor.net/uploads/4/6/7/4/46744983/4440405_orig.png)