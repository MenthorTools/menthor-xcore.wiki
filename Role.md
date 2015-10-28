# Role

A **«Role»** is a construct used to represent **anti-rigid** specializations of identity providers («Kind», «Collective», «Quantity», «Relator», «Mode» and «Quantity») that are instantiated in relational contexts. All instances of a particular Role must follow the same identity principle.

Here are some examples of roles:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/role-examples.png)

### Usage constraints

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

**Q1:** Are subkinds only used to specialize kinds?<br>
**A1:** No! Even though the name might be a little misleading, a «Subkind» may be used to specialize any identity provider, which includes «Collective», «Quantity» and «Relator». 

### Usage Examples

**EX1:** Usually, subkinds come in groups, like in the examples below:

![](https://github.com/MenthorTools/ontouml/blob/master/docs/img/subkind-application-2.png)

**EX2:** Fragment from the Normative Acts Ontology ([see more](http://www.menthor.net/normative-acts.html)):

![](http://www.menthor.net/uploads/4/6/7/4/46744983/7458727_orig.png)

**EX3:** Fragment of a conceptual model about Brazilian Universities ([see more](http://www.menthor.net/university.html)):

![](http://www.menthor.net/uploads/4/6/7/4/46744983/5083146_orig.png) 