# Relator

### Overview
**Provides Identity:** Yes<br>
**Identity Principle:** Single<br>
**Rigidity:** Rigid<br>
**Dependency:** Mandatory<br>
**Allowed Supertypes:** «Category», «Mixin»<br>
**Allowed Subtypes:** «Subkind», «Role», «Phase»<br>
**Forbidden Associations:** «SubCollectionOf», «SubQuantityOf», «ComponentOf» and «Structuration»<br>
**Abstract:** No restriction (default: false)<br>

### Definition
The **«Relator»** construct is used to represent truth-makers of material relations, i.e., the "things" that must exist in order for two or more individuals to be connected by material relations. Because of this nature, relators are always dependent on other individuals to exist. 

Here are some examples of concepts classified as relators:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/relator-examples.png)

Note that the Relator meta-class is analogous to the Kind, Collective and Quantity meta-classes, in the sense that it is rigid and provide an identity principle for its instances. The difference is that, instead of representing functional complexes, quantities or collections, a «Relator» represents the objectification of relational properties. The direct consequence is that relators can also be specialised by subkinds, phases and roles, and generalised by categories and mixins. 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/relator-application-1.png) 

### Constraints

**C1:** A «Relator» must always be connected (directly or indirectly) to at least one relation stereotyped as «Mediation»

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/relator-forbidden-1.png)

**C2:** The sum of the minimum cardinalities of the opposite ends of the mediations connected (directly or indirectly) to the relator must be greater or equal to 2.

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/relator-application-2.png)

**C3:** A «Relator» cannot have an identity provider («Kind», «Collective», «Quantity», «Relator», «Mode» and «Quantity») as its direct or indirect super-type. 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/relator-forbidden-2.png)

**C4:** A «Relator» cannot have types that inherit identity («Subkind», «Role» and «Phase») as its direct or indirect super-type.

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/relator-forbidden-3.png)

**C5:** A «Relator» cannot have types that aggregate individuals with different identity principles  («Category», «RoleMixin» and «Mixin») as its direct or indirect subtypes. 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/relator-forbidden-5.png)

**C6:** As a rigid type, a «Relator» cannot have any anti-rigid type («Role», «RoleMixin» and «Phase») as its direct or indirect super-type. 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/relator-forbidden-4.png)

### Examples

**EX1:** Conceptual model about the Catholic Clergy ([see more](http://www.menthor.net/clergy.html)):

![](http://www.menthor.net/uploads/4/6/7/4/46744983/583962_orig.png)

**EX2:** Fragment of a conceptual model representing the worldview of a possible parking lot management system ([see more](http://www.menthor.net/parking-lot.html)):

![](http://www.menthor.net/uploads/4/6/7/4/46744983/9801115_orig.png)

**EX3:** UFO-S fragment focused on service offering ([see more](http://www.menthor.net/ufo-s.html)):

![](http://www.menthor.net/uploads/4/6/7/4/46744983/4586621_orig.png)

**EX4:** Fragment of a conceptual model about the human genome ([see more](http://www.menthor.net/cshg.html)):

![](http://www.menthor.net/uploads/4/6/7/4/46744983/3610560_orig.png)
