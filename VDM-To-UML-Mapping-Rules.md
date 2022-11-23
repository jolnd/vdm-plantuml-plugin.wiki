## 1: Class Declarations

...

## 2: Non-Associative Class Members 

...

## 3: Operations and Functions

...

## 4: Access Modifiers

...

## 5: Static Definitions

...

## 6: Inheritance

...

## 7: Object Reference Typed Class Member

If the type of a VDM instance variable is of object reference type
the corresponding UML representation is an association. 
The identifier of the instance variable is given as the role name of the association,
and the direction of the association is defined as starting at the class to which the component belongs 
and going to value of the object reference type.

## 8: Class Member Collections of Object Reference types

When the type of an instance variable is a collection type with a object reference type as its
sub-type, the corresponding UML representation is an association, 
where the multiplicity is defined by which kind of collection is used.
 
	### 8.1 Sets
	A set of object reference types is represented in UML as an unordered association 
	with multiplicity of zero-to-many. If the set1 is used the multiplicity of one-to-many instead. 

	### 8.2 Sequences
	A sequence of object reference types is represented in UML as an ordered association 
	with multiplicity of zero-to-many. If the seq1 is used the multiplicity of one-to-many instead.

	### 8.3 A mapping from a type or classname to a object reference type or collection of object reference types
	is represented in UML as a qualified association, with multiplicity defined following rule 7, 8.1 or 8.2. 
	If the collection of object reference types in the map, is itself a map, the resulting UML is not an association,
	but a regular instance variable instead. When deciding if a map type from a type A to a type B
 	is an association, type B is considered. 

## 9: Optional class member object reference types

An optional instance variable with a object reference sub-type, corresponds to an UML association 
with a multiplicity of zero-to-one.
