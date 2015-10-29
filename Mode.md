# Mode

### Overview
**Provides Identity:** Yes<br>
**Identity Principle:** Single<br>
**Rigidity:** Rigid<br>
**Dependency:** Mandatory («Characterization»)<br>
**Allowed Supertypes:** «Category», «Mixin»<br>
**Allowed Subtypes:** «SubKind», «Role», «Phase» <br>
**Forbidden Associations:** «Structuration», «ComponentOf», «SubCollectionOf», «MemberOf», «SubQuantityOf», «Derivation»<br>
**Abstract:** No restriction (default: false)<br>

### Definition

A **«Mode»** is a particular type of intrinsic property that has no structured value. Like qualities, modes are also individuals that existentially dependen on their bearers. Types stereotyped as «Mode» are also **rigid**. 

You can find some examples of modes below:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/mode-examples.png)

### Constraints

**C1:** Every «Mode» must be (directly or indirectly) connected to an association end of at least one «characterization» relation. 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/mode-application-1.png)

**C2:** The multiplicity of the characterized end (opposite to the Mode) must be exactly one. Therefore, the following examples are forbidden.

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/mode-forbidden-3.png)

**C3:** Modes cannot have as ancestors the following types: «Kind», «Quantiy», «Collective», «Subkind», «Role», «RoleMixin», «Phase», «Relator», «Mode», «Quality». 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/mode-forbidden-2.png)

**C4:** Modes cannot have as descendants the following types: «Kind», «Quantiy», «Collective», «RoleMixin», «Category», «Mixin», «Relator», «Mode», «Quality». 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/mode-forbidden-1.png)

### Examples

**EX1:** Fragment from the Configuration Management Task Ontology ([see more](http://www.menthor.net/cmto.html)):

![](http://www.menthor.net/uploads/4/6/7/4/46744983/6216663_orig.png)

**EX2:** Fragment from the OntoUML Org Ontology (O3) ([see more](http://www.menthor.net/o3.html)):

![](http://www.menthor.net/uploads/4/6/7/4/46744983/4611138_orig.png)