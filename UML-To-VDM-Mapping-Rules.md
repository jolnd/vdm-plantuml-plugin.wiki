## 1: Class declarations
There is a one-to-one relationship between classes in UML and classes in VDM++. 
	
## 2: Attributes 
Attributes inside a UML class are represented as
instance variables, types or values inside the corresponding VDM++ class.
 
#### 2.1: Attribute Stereotypes
instance variables, types and values are differentiated from each other using stereotypes.
If no stereotype is used, the attribute is considered an instance variable.

## 3: Functionality 
Operations inside a UML class are represented as functions or operations in
the Corresponding VDM++ class.

#### 3.1: Functional Stereotypes
Operations and functions are differentiated from each other using stereotypes.
If no stereotype is used, the attribute is considered an operation.

## 4: Access modifiers 
All member declarations can have access modifiers at both the UML class
diagram; the VDM++ level and the mapping rules for these are one to one,
with the exception that undefined and package at the UML class diagram level 
are considered as private at the VDM++ level.

## 5: Static definitions
There is a one-to-one relationship between Static member declarations at the VDM++ level 
and static member declarations at the UML class diagram level.

## 6: Inheritance
There is a one-to-one relationship between inheritance
in UML class diagrams and inheritance in VDM++.

## 7: Associations
Associations between UML classes must be given a role name and a direction. 
The association is represented in VDM++ as an instance variable in the associating class, 
with the role name as its identifier.

#### 7.1: Omitted Relations
At the VDM++ level, an instance variable can only result in an association at the UML diagram level, 
if the type of the instance variable is an object reference to a class OR 
a set, sequence, map or optional type with an object reference to a class as its subtype.


## 8: Qualified Associations
Qualified associations use a type (or a class name) as the qualifier and are
modelled as an instance variable mapping from the qualifier type to an end sub-type using the map type.

#### 8.1: Unique Association End
If the mapping from the qualifier to the end sub-type is unique, 
the association is modelled as an injective mapping instead, using the 'inmap' type.

## 9: Association Multiplicity
The multiplicity and ordering of UML relations determines
the type of the corresponding VDM++ instance variable for regular associations 
and the value of the end sub-type of the corresponding mapping for qualified associations.

#### 9.1: Unspecified Multiplicity
If no multiplicity is specified, the association is modelled in VDM++ as
an object reference type.

#### 9.2: Unordered Association 
An unordered association with a multiplicity of zero-to-many is modelled in VDM++ as
a set of object reference types, using the set type.
If the multiplicity is one-to-many, the set1 type is used instead.

#### 9.3: Ordered Association 
An ordered association with a multiplicity of zero-to-many is modelled in VDM++ as
a sequence of object reference types, using the seq type.
If the multiplicity is one-to-many, the seq1 type is used instead.

#### 9.4: Optional Association
Any association with a multiplicity of "0..1" is modelled in VDM++ as an optional type as its type 
and, an object reference type as its sub-type.