# Quality

### Overview
**Provides Identity:** Yes<br>
**Identity Principle:** Single<br>
**Rigidity:** Rigid<br>
**Dependency:** Mandatory («Characterization»)<br>
**Allowed Supertypes:** «Category», «Mixin»<br>
**Allowed Subtypes:** «SubKind», «Role», «Phase» <br>
**Forbidden Associations:** «ComponentOf», «SubCollectionOf», «MemberOf», «SubQuantityOf», «Derivation»<br>
**Abstract:** No restriction (default: false)<br>

### Definition

A **«Quality»** is a particular type of intrinsic property which has an structured value. Qualities are things that are existentially dependent on the things they characterize, called their bearers. Types stereotyped as «Quality» are also **rigid**. 

OntoUML differentiates between three types of qualities: 
* **Perceivable**, which capture qualities that could be measured by an agent with the appropriate instrument, like weight, height, color and speed.
* **Non-Perceivable**, which represent properties which cannot be directly measured by an instrument, like currency.
* **Nominal**, which are used to make reference to an individual, like one's name, a book's ISBN or a credit card number. 

Find in the next figure some examples of qualities:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/quality-examples.png)

You can define different types of geometrical structures for a quality value using dimensions and domains. Here is an example:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/quality-application-2.png)

### Constraints

**C1:** A Quality must always be connected, through a characterization to another type. 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/quality-application-1.png)

**C2:** The multiplicity of the characterized end (opposite to the quality) must be exactly one. Therefore, the following examples are forbidden.

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/quality-forbidden-1.png)

**C3:** Qualtities cannot have as ancestors the following types: «Kind», «Quantiy», «Collective», «Subkind», «Role», «RoleMixin», «Phase», «Relator», «Mode». 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/quality-forbidden-2.png)

**C4:** Qualtities cannot have as descendants the following types: «Kind», «Quantiy», «Collective», «RoleMixin», «Category», «Mixin», «Relator», «Mode». 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/quality-forbidden-3.png)

### Common questions: 

**Q1:** Can I represent the property "height" as an attribute instead of a Quality?<br>
**A1:** Yes. The decision to represent attributes or qualities is entirely up to you. It is useful to represent properties as qualities when you want to define different escales for the same characteristic. For instance, if you want to model that a Person has a "height" property, which can be measured in meters or centimeters you should explicitly represent the Height quality.

![](https://github.com/MenthorTools/ontouml/blob/9fc688f8fb3788010180500d334311519558e9e5/docs/img/quality-application-3.png)

### Examples

**EX1:** Fragment from the Configuration Management Task Ontology ([see more](http://www.menthor.net/cmto.html)):

![](http://www.menthor.net/uploads/4/6/7/4/46744983/3330820_orig.png)

**EX2:** Fragment from the OntoUML Org Ontology (O3) ([see more](http://www.menthor.net/o3.html)):

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/kind_example_o3.png)

