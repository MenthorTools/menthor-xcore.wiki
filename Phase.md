# Phase

### Overview
**Provides Identity:** No<br>
**Identity Principle:** Single<br>
**Rigidity:** Anti-Rigid<br>
**Dependency:** Optional<br>
**Allowed Supertypes:** «Kind», «SubKind», «Quantity», «Collective», «Relator», «Quality», «Mode», «Phase»<br>
**Allowed Subtypes:** «Phase», «Role»<br>
**Forbidden Associations:** «Structuration»<br>
**Abstract:** No restriction (default: false)<br>

### Definition
The **«Phase»** stereotype is used to represent **anti-rigid** subtypes of identity providers («Kind», «Collective», «Quantity», «Relator», «Mode» and «Quantity») that are instantiated by changes in intrinsic properties (e.g. the age of a person, the color of an object, the condition of a car). All instances of a particular «Phase» must follow the same identity principle. Phases always come in partitions.

*Tip: When defining a phase partition, think about which property (or properties) variation is causing the instantiation of the phases and include it in your model. For instance, when defining the phases Child, Adult and Elder for Person, you should include an age property for the type Person.*

Here are some examples of phases:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/phase-examples.png)

### Constraints

**R1:** A «Phase» must always have **exactly one identity provider** («Kind», «Collective», «Quantity», «Relator», «Mode», «Quantity») as an ancestor (a direct or indirect super-type). Our examples above should be modelled as:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/phase-application-1.png)

**R2:** A «Phase» must always be part of a partition (a generalization set disjoint and complete). Modeling a Phase as in example below is forbidden:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/phase-forbidden-2.png)

**R3:** A «Phase» cannot be a direct subtype of a «RoleMixin» or «Category».

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/phase-forbidden-3.png)

**R4:** A «Phase» cannot be a super-type of a rigid type («Kind», «Collective», «Quantity», «Relator», «Mode», «Quantity», «Subkind», «Category»).

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/phase-forbidden-1.png)

**R4:** A «Phase» cannot be a super-type of a mixin type («Category», «RoleMixin», «Mixin»).

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/phase-forbidden-4.png)
