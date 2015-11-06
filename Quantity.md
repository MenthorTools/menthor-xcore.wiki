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

### Constraints
**C1:** A «Quantity» cannot have an identity provider («Kind», «Collective», «Quantity», «Relator», «Mode» and «Quantity») as its direct or indirect super-type. 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/relator-forbidden-1.png)

**C2:** A «Quantity» cannot have types that inherit identity («Subkind», «Role» and «Phase») as its direct or indirect super-type.

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/relator-forbidden-2.png)

**C3:** A «Quantity» cannot have types that aggregate individuals with different identity principles  («Category», «RoleMixin» and «Mixin») as its direct or indirect subtypes. 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/relator-forbidden-3.png)

**C4:** As a rigid type, a «Quantity» cannot have any anti-rigid type («Role», «RoleMixin» and «Phase») as its direct or indirect super-type. 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/relator-forbidden-4.png)