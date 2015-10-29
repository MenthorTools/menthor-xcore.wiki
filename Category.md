# Category

### Overview
**Provides Identity:** No<br>
**Identity Principle:** Multiple<br>
**Rigidity:** Rigid<br>
**Dependency:** Optional<br>
**Allowed Supertypes:** «Category», «Mixin»<br>
**Allowed Subtypes:** «Subkind», «Kind», «Collective», «Quantity», «Relator»<br>
**Forbidden Associations:** «Structuration»<br>
**Abstract:** True<br>

### Definition
A **«Category»** is a rigid mixin that does not require a dependency to be specified. It is used to aggregate essential properties to individuals which following different identity principles. 

Let's see some examples:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/category-examples.png)

Categories are usually used in a refactoring process. For example, let's suppose that you defined two classes in your model, Person and Animal. Now you want to state that either people and animals have a weight. You than create a «Category», which has weight, and generalize the existing classes into it.

### Constraints

**C1:** A «Category» is always abstract. Notice that abstract classes are represented with an *italic* label.

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/category-application-1.png)

**C2:** A «Category» aggregate individuals that follow different identity principles, therefore it may not have as ancestor the following constructs: «Kind», «Quantity», «Collective», «Subkind», «Role», «Phase», «Relator», «Mode», «Quality». 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/category-forbidden-1.png)

**C3:** A «Category» is a rigid construct, therefore it cannot have as ancestor an anti-rigid type, as: «Role», «RoleMixin», «Phase». 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/category-forbidden-3.png)

**C4:** Categories cannot have as descendants the following types: «Mixin», «Role», «Phase». 

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/category-forbidden-2.png)

### Examples

**EX1:** Fragment from the Configuration Management Task Ontology ([see more](http://www.menthor.net/cmto.html)):

![](http://www.menthor.net/uploads/4/6/7/4/46744983/3330820_orig.png)

**EX2:** Fragment from the OntoUML Org Ontology (O3) ([see more](http://www.menthor.net/o3.html)):

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/kind_example_o3.png)