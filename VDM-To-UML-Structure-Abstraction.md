
### VDM2UML Type Abstraction - Not yet implemented
This feature is not yet implemented.

The VDM2UML type abstraction effects how compound types are represented in UML and can prevent class diagrams from becoming cluttered and verbose.
The tradeoff is that the translation is no longer bi-directional since information about types may be lost. This is an optional feature, enabled by default. To see how to turn abstraction off, see the [translate to UML section of the VDM VSCode wiki](https://github.com/overturetool/vdm-vscode/wiki/Translation#translate-to-uml) 

The VDM type abstraction splits VDM compound types into two groups. The groups are the primary compound types, $C_{0}$ and the secondary compound types, $C_{1}$. 

$C_{0} = set, seq, map, optional$

$C_{1} = product, union$. 

Each group has a different capacity determined by $\gamma_{0}$, $\gamma_{1} \in Z*$, for $C_{0}$, $C_{1}$ respectively.

The capacity determines how many compound types any given type can compose, before it is deemed too complicated for UML and therefore in need of abstraction. 

A compound type with multiple compound types within it, will belong to the group of the outer compound type. All non-basic types in the inner type count towards the capacity. If the capacity is reached, abstraction will be done in accordance to which group the type belongs to.    


```
abstraction = C_0 abstraction 
	    | C_1 abstraction

	C_0 abstraction = ‘seq of’ type_a
			| ‘set of’ type_a
			| ‘[’ type_a ‘]’ 
			| ‘map’ type_a | basic type ‘to’ type_a | basic type

		type_a = c_0'
		       | c_1'

			c_0' = set...
			     | seq...
			     | [...]

			c_1' = ‘*’ {‘*’}
			     | ‘|’ {‘|’}

	C_1 abstraction = c_1'
```
The capacity for a map type is $2\gamma_{0}$, since a map has a minimum of two subtypes. This is also why a map type can have a basic type as one of its subtypes and still be abstracted, if the other subtype consists of enough compound sub-types to exceed the capacity. 

For $c_1'$, the number of symbols used is given by $n-1$ where n is the number of subtypes in the non-abstracted compound type. 

#### Examples: 
Let $\gamma_{0} = 1$, $\gamma_{1} = 3$

| Original Type | Capacity Used | Abstraction |
| ----------- | ----------- | ----------- |
| nat \| nat \| nat \| nat| 3 |  Not abstracted|
| bool * seq of map nat to nat | 3 | Not abstracted|
| map set of char to token * bool| 2 | Not abstracted|
| set of seq of char| 1 | Not abstracted|
| nat \| seq of set of char \| nat | 4 | \|\| |
| set of seq of char * bool | 2 | set of seq...|
| set of bool * nat * token | 2 | set of **|
| [(char * nat) \| (seq of nat)] | 4 | [ \| ] |
| map seq of (char * nat) to set of nat | 3 | map seq... to set...|
| map (set of nat \| char) to (bool * bool)| 3 | map set... to * |
| map set of (nat \| char) to [nat]| 3 | map set... to [...] |