# Subkind

### Overview

**Provides Identity:** No<br>
**Identity Principle:** Single<br>
**Rigidity:** Rigid<br>
**Dependency:** Optional<br>
**Allowed Supertypes:** «Kind», «SubKind», «Quantity», «Collective», «Relator», «Quality», «Mode», «Category», «Mixin»<br>
**Allowed Subtypes:** «SubKind», «Role», «Phase»<br>
**Forbidden Associations:** «Structuration»<br>
**Abstract:** No restriction (default: false)<br>

### Definition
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

**Q1:** Are subkinds only used to specialize kinds?<br>
**A1:** No! Even though the name might be a little misleading, a «Subkind» may be used to specialize any identity provider, which includes «Collective», «Quantity» and «Relator». 

### Usage Examples

**EX1:** Usually, subkinds come in groups, like in the examples below:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/subkind-application-2.png)

**EX2:** Fragment from the Normative Acts Ontology ([see more](http://www.menthor.net/normative-acts.html)):

![](http://www.menthor.net/uploads/4/6/7/4/46744983/7458727_orig.png)

**EX3:** Fragment of a conceptual model about Brazilian Universities ([see more](http://www.menthor.net/university.html)):

![](http://www.menthor.net/uploads/4/6/7/4/46744983/5083146_orig.png) 