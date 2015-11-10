# Collective

### Overview
**Provides Identity:** Yes<br>
**Identity Principle:** Single<br>
**Rigidity:** Rigid<br>
**Dependency:** Optional<br>
**Allowed Supertypes:** «Category», «Mixin»<br>
**Allowed Subtypes:** «Subkind», «Role», «Phase»<br>
**Forbidden Associations:** «ComponentOf», «SubQuantityOf», «Derivation» and «Structuration»<br>
**Abstract:** No restriction (default: false)<br>

### Definition

The **«Collective»** construct is used to represent **rigid** concepts that provide an **identity principle** for their instances. The main characteristic of a «Collective» is that it has an homogenous internal structure, i.e., all parts are perceived in the same way by the whole (see the [MemberOf]() relation for more details about members of collections).

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/collective-examples.png)

As the other identity provider stereotypes (Kind, Collective, Relator and Mode), a Quality can be specialized by subkinds, phases and roles, as well as generalized by mixins and categories.

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/relator-application-1.png) 

### Constraints
**C1:** A «Collective» cannot have an identity provider («Kind», «Collective», «Quantity», «Relator», «Mode» and «Quantity») as its direct or indirect super-type. 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/collective-forbidden-1.png)

**C2:** A «Collective» cannot have types that inherit identity («Subkind», «Role» and «Phase») as its direct or indirect super-types.

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/collective-forbidden-2.png)

**C3:** A «Collective» cannot have types that aggregate individuals with different identity principles  («Category», «RoleMixin» and «Mixin») as its direct or indirect subtypes. 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/collective-forbidden-3.png)

**C4:** As a rigid type, a «Collective» cannot have any anti-rigid type («Role», «RoleMixin» and «Phase») as its direct or indirect super-type. 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/collective-forbidden-4.png)