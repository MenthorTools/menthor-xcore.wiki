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