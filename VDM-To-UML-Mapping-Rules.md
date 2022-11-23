## 1: Class Declarations
There is a one-to-one relationship between classes in VDM++ and classes in UML.

## 2: Non-Associative Class Members 
Non object reference typed instance variables as well as all types and values inside a VDM++ class are represented in the corresponding UML class as an attribute.

#### 2.1: Class Members Stereotypes
Types and values must be given a stereotype to differentiate them from instance variables, at the UML class diagram level.

## 3: Operations and Functions
Operations and functions in a VDM++ class are represented in the corresponding UML class as an operation.

#### 3.1: Function Stereotype
Functions must be given a stereotype to differentiate them from operations, at the UML class diagram level.


## 4: Access Modifiers
All member declarations can have access modifiers at both the UML class diagram; the VDM++ level and the mapping rules for these are one to one, with the exception that undefined and package at the UML class diagram level are considered as private at the VDM++ level.

## 5: Static Definitions
There is a one-to-one relationship between static member declarations at the UML class diagram level and static member declarations at the VDM++ level.

## 6: Inheritance
There is a one-to-one relationship between inheritance in UML class diagrams and inheritance in VDM++.


## 7: Object Reference Typed Class Member
If the type of a VDM instance variable is of object reference type
the corresponding UML representation is an association. 
The identifier of the instance variable is given as the role name of the association,
and the direction of the association is defined as starting at the class to which the component belongs 
and going to value of the object reference type.

## 8: Class Member Collections of Object Reference types
When the type of an instance variable is a collection type with a object reference type as its
sub-type, the corresponding UML representation is an association, where the multiplicity is defined by which kind of collection is used.
 
#### 8.1 Sets
A set of object reference types is represented in UML as an unordered association 
with multiplicity of zero-to-many. If the set1 is used the multiplicity of one-to-many instead. 
#### 8.2 Sequences
A sequence of object reference types is represented in UML as an ordered association 
with multiplicity of zero-to-many. If the seq1 is used the multiplicity of one-to-many instead.
#### 8.3 A mapping from a type or classname to a object reference type or collection of object reference types
is represented in UML as a qualified association, with multiplicity defined following rule 7, 8.1 or 8.2. If the collection of object reference types in the map, is itself a map, the resulting UML is not an association, but a regular instance variable instead. When deciding if a map type from a type A to a type B is an association, type B is considered. 

## 9: Optional class member object reference types
An optional instance variable with a object reference sub-type, corresponds to an UML association 
with a multiplicity of zero-to-one.
