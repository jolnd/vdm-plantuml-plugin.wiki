
### Access specifiers
Access specifiers correspond directly to element visibility in UML.

Visibility is defined as:

``` 
visibility = ‘+’
	   | ‘-’
	   | ‘#’    
``` 
For public, private and protected, respectively. The default visibility to any component is private.


### Class Declarations:
There is a one-to-one relationship between classes in UML and classes in VDM++/VDM-RT. 
Attributes and operations in PlantUML are defined within class declarations. 

```
Syntax: class = ‘class’ identifier [class body] 

		class body = ‘{’ [definition block] ‘}’
			
			definition block = attribute definitions
					 | operation definitions		   
```

### Attribute Definitions:
UML attributes occur when translating a VDM instance variable, type, or value to UML.

```
Syntax: attribute definition = [visibility] identifier ‘:’ type [attribute stereotype]

	attribute stereotype = ‘<<type>>’
			     | ‘<<value>>’	
```
The attribute stereotype is used to differentiate between types, values, and instance variables. If no stereotype is used, the attribute is considered an instance variable.  

### Operation Definitions:
UML operations occur when translating VDM operations or functions to UML.

```
Syntax: operation definition = [visibility] identifier ‘(’ [type] ‘)’ ‘:’ type' [operation stereotype]

``` 
Where `type` is the discretionary type which the operation takes as argument, and `type'` is the discretionary return type of the operation.   
```
	operation stereotype = ‘<<function>>’
```
The operation stereotype is used to differentiate between VDM functions and operations. If no stereotype is used, the algorithm is considered an operation.


### Association Definitions:
UML associations occur when the type of a VDM instance variable is a class or when the instance variable is a set, sequence or map type with a class as its subtype. When deciding if a map type from a type A to a type B is an association, type B is considered. Associations in PlantUML are defined after [class declarations](https://github.com/jolnd/vdm-plantuml-plugin#class-declarations)

The use of set and sequence types dictate the multiplicity of the association and the use of the map type produce a qualified association.

```
Syntax:	association definition = class [qualification] ‘-->’ [multiplicity] class' ‘:’ [visibility] variable 
``` 

Where `class` is the identifier of the associating object, `class'` is the identifier of the associated object and `variable` is the identifier of the instance variable that is defined by the association. 


``` 

	qualification = general map type
		      | injective map type

	general map type = ‘"[’ type ‘]"’ 
	injective map type = ‘"[(’ type ‘)]"’ 


	multiplicity = set type
		     | seq type

	set type = set0 type
		 | set1 type
		 

		set0 type = ‘"*"’
		set1 type = ‘"1..*"’

	seq type = seq0 type
		 | seq1 type

		set0 type = ‘"(*)"’
		set1 type = ‘"(1..*)"’
    
``` 
 When deciding if a map type from a type A to a type B is an association, type B is considered. 
The use of set and sequence types dictate the multiplicity of the association and the use of the map type produce a qualified association.

