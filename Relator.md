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

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/relator-forbidden-4.png)

**C6:** As a rigid type, a «Relator» cannot have any anti-rigid type («Role», «RoleMixin» and «Phase») as its direct or indirect super-type. 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/relator-forbidden-5.png)

### Examples

**EX1:** Conceptual model based on the Music Ontology ([see more](http://www.menthor.net/music-ontology.html)):

![](http://www.menthor.net/uploads/4/6/7/4/46744983/158347_orig.png)

**EX2:** Fragments extracted from the OntoUML Org Ontology (O3), a model about the active structure of organisations ([see more](http://www.menthor.net/o3.html)):

![](http://www.menthor.net/uploads/4/6/7/4/46744983/1640366_orig.png)

![](http://www.menthor.net/uploads/4/6/7/4/46744983/3077875_orig.png)