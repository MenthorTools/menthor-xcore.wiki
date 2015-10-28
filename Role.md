# Role

### Overview

**Provides Identity:** No<br>
**Identity Principle:** Single<br>
**Rigidity:** Anti-rigid<br>
**Dependency:** Relationally Dependent<br>
**Allowed Supertypes:** «Kind», «SubKind», «Quantity», «Collective», «Relator», «Phase», «Role», «RoleMixin»<br>
**Allowed Subtypes:** «Role»<br>
**Allowed Associations*:** All but «Structuration»<br>

\* Contextual usage of the role construct might restrict the usage of some relation types.

### Definition

A **«Role»** is a construct used to represent **anti-rigid** specializations of identity providers («Kind», «Collective», «Quantity», «Relator», «Mode» and «Quantity») that are instantiated in relational contexts. All instances of a particular Role must follow the same identity principle.

Here are some examples of roles:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/role-examples.png)

### Constraints

**R1:** A «Role» must **always** have exactly one identity provider («Kind», «Collective», «Quantity», «Relator», «Mode», «Quantity») as an ancestor (a direct or indirect super-type). To model our list of roles presented above, we should given them identity providers:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/role-application-1.png)

**R2:** Every «Role» must be connected, directly or indirectly, to a «mediation» relation, since it is a relationally dependent construct. Continuing our example above, we should do the following:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/role-application-2.png)

Remember that you can't defined a relational dependency with a minimum cardinality of zero. Therefore, the fragment below is wrong!

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/role-forbidden-1.png)

**R3:** A «Role» cannot be a supertype of a rigid type («Kind», «Subkind», «Collective», «Quantity», «Relator», «Category»). 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/role-forbidden-2.png)

**R4:** A «Role» cannot be a supertype of a mixin types («Category», «RoleMixin», «Mixin»). 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/role-forbidden-3.png)

### Common questions: 

**Q1:** Can I define multiples dependencies for a «Role»?<br>
**A1:** Yes, there is no restriction in the number of dependencies one can define for a «Role». However, think carefully before doing so. You might be adding some unwanted instantiations to your ontology. This is an Ontological Anti-Pattern, called Multiple Dependency (read more about it [here](https://www.researchgate.net/publication/268220197_Ontology_Validation_for_Managers))

**Q2:** Can a «Role» be used to specialize another «Role»?<br>
**A2:** Yes, there is no restriction regarding it. Again, take care when doing so. Since the language only require at least one indirect dependency for a «Role», you might forget to define additional dependencies for the sub-types.

### Usage Examples

**EX1:** Conceptual model about roles in the Catholic clergy ([see more](http://www.menthor.net/clergy.html)):

![](http://www.menthor.net/uploads/4/6/7/4/46744983/583962_orig.png)

**EX2:** Fragment from an ontological analysis of a Human Genome scheme ([see more](http://www.menthor.net/normative-acts.html)):

![](http://www.menthor.net/uploads/4/6/7/4/46744983/8075130_orig.png)

**EX3:** Fragment of the OntoUML Org Ontology (O3) ([see more](http://www.menthor.net/o3.html)):

![](http://www.menthor.net/uploads/4/6/7/4/46744983/6461429_orig.png)

