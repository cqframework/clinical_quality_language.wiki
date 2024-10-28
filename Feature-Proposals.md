# Models in CQL

## Rationale

Models are currenly defined as XML.  This has three consequences:

* Library authors cannot define their own named types unless they create a model;
* Tooling authors need XML capability in addition to ANTLR capability;
* Writing new models is challenging.

If types, conversions, contexts, and other built-in system features could be expressed natively in CQL, we could eliminate all three of these burdens.

## Proposal

### Define canonical URI as part of the declaration

The current library declaration in CQL has this grammar:

```
libraryDefinition
    : 'library' qualifiedIdentifier ('version' versionSpecifier)?
    ;
```
These declarations look like this in CQL:
```
library FHIRHelpers version '4.0.1'
```

Models have a URL as part of their declaration:

```xml
<ns4:modelInfo name="System" version="1.0.0" url="urn:hl7-org:elm-types:r1" targetQualifier="system"
               xmlns:ns4="urn:hl7-org:elm-modelinfo:r1" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
```

This URL is the canonical identifier for the model.  Currently, the model's URL is encoded in named type specifiers in generated ELM, e.g.:

```json
{
  "type" : "NamedTypeSpecifier",
  "name" : "{http://hl7.org/fhir}Observation"
}
```

To remain backward compatible with existing ELM tooling, libraries that are taking the place of models in the tooling need to be able to express their canonical URL so that this information can be added to type specifiers.

The proposed syntax is:

```
library System : 'urn:hl7-org:elm-types:r1' version '1.0.0'
```

This syntax is similar to value set declarations with versions, e.g.:
```
valueset "Advanced Illness": 'https://www.ncqa.org/fhir/ValueSet/2.16.840.1.113883.3.464.1004.1465' version '2024.0.0'
```

The new grammar becomes:
```
libraryDefinition
    : 'library' qualifiedIdentifier ('version' versionSpecifier)?
    ;
```

The ELM `VersionedIdentifier` node that captures this information currently would look like this:
```xml
<identifier id="{urn:hl7-org:elm-types:r1}System" version="1.0.0"/>
```
Alternatively, it could be:
```xml
<identifier id="System" system="urn:hl7-org:elm-types:r1" version="1.0.0"/>
```
Or, the schema could be updated to add a `url` property to capture the library's canonical URL.  This would require updating the ELM schema to a new version.

## Simple type declarations

The major purpose of a model today is to declare the types available to CQL language.  Like all languages, some types must be assumed to exist and be provided by the tooling.  In models today, these are declared as simple types, like this:
```xml
<ns4:typeInfo xsi:type="ns4:SimpleTypeInfo" name="System.Any"/>
<ns4:typeInfo xsi:type="ns4:SimpleTypeInfo" name="System.Boolean" baseType="System.Any"/>
```
A _simple_ type is one that cannot be described in terms except as of itself.  CQL runtime execution environments are required to be able to represent these simple types.

The grammar for defining these will be:
```
simpleTypeDefinition:
	'define' accessModifier? 'simple' 'type' qualifiedIdentifier baseTypeSpecifier?;

baseTypeSpecifier:
	'extends' (namedTypeSpecifier | genericTypeSpecifier)
```

Like all definitions, simple types can be public or private.  Model libraries should make these public.  These will look like this in CQL:
```
define public simple type Any

define public simple type Boolean extends System.Any
```
Simple types should be used only in the standard CQL System model, since they create burden for tooling authors who must be able to handle these.

Instead of the `simple` keyword, we may want to consider either `primitive` or `external` instead.  `simple` is chosen here to align with existing model nomenclature, but it could lead to authors thinking that types without elements are `simple`, which is not the case.

The extends clause names the type's base type.  Types in CQL can only have one base type.

## Class type declarations

Class types are defined without the `simple` modifier, e.g.:
```
define public type Quantity extends System.Any {
  value System.Decimal,
  unit System.String
}
```

The grammar for this construct is:
```
classTypeDefinition:
  'define' accessModifier? 'type' qualifiedIdentifier baseTypeSpecifier? typeElements?;
typeElements:
  '{' ((typeElementDefinition ',')* typeElementDefinition )? '}';

typeElementDefinition:
  identifier (typeSpecifier | elementFunction)

elementFunction:
   'function(' operandDefinition? ')' 'returns' typeSpecifier ':' (functionBody | 'external')
```
Element definitions consist of the element identifier followed by either a type specifier or a function.

The type specifier form works like existing tuple type definitions do.

The function form supports model mapping which currently uses the `target` attribute, for example in parts of QICore:

```xml
<element name="period" target="FHIRHelpers.ToInterval(%value)" description="Time period when address was/is in use" definition="Time period when address was/is in use.">
  <elementTypeSpecifier xsi:type="IntervalTypeSpecifier">
    <pointTypeSpecifier namespace="System" name="DateTime" xsi:type="NamedTypeSpecifier"/>
      </elementTypeSpecifier>
    </element>
</element>
```
This can be expressed using the function syntax like this:

```
define type Address extends QICore.Element {
  period function(period QICore.Period) returns System.Interval<System.DateTime>: FHIRHelpers.ToInterval(period)
}
```
For functions that take a single operand, the type of the operand is the pre-transformed element type.  The purpose of this example, taken from the `QICore.Address` type, is to transform the `period` element from being its native `FHIR.Period` type into a `System.Interval<System.DateTime>`.  Implementations should replace `Property` accesses to the `period` element of `QICore.Address` with the body of the function, binding the operand to the original `Property` node.

Note that derived types can define functional elements that exist in their base type hierarchy, for example:
```
define type Immunization extends FHIR.Immunization {
   vaccineCode function(code FHIR.CodeableConcept) returns List<System.Code>: if code is null and reference is not null then "Code from reference"(reference)
}

```
Note that the entire instance is automatically in scope for these functions, allowing element functions to refer to other elements.  This requires that the same cycle detection requirements that exist in library scope applies to instance scope also, e.g.:
```
define type "Has recursion" {
  x function() returns System.Integer: y
  y function() returns System.Integer: x // error; cycle detected.
}
```

Type elements can also be defined without operands, creating computed properties, for example:
```
define type "Measurement Period" extends Interval<System.Date> {
  "Duration in days" function() returns System.Integer: duration in days between low and high
}
```
Element functions always require a `returns` clause, so that it is easy for readers and tooling to see what the type of the element will be quickly and easily, without having to read the entire body of the function.

## Generic type declarations

Generic types can be declared, e.g.:
```
define generic type Interval<T> extends System.Any
	where T: Choice<System.Integer,System.Long,System.Decimal,System.Quantity,System.DateTime,System.Date,System.Time>
{
  lowClosed System.Boolean,
  low T,
  highClosed System.Boolean,
  high T
}
```

This type declaration has two additional components.  

First, the type's _type parameters_ are expressed using `<T>`. Implementations are allowed to limit the number of generic type parameters they support; existing implementations likely only support single type parameters.

Second, they describe _type constraints_ which are stipulated with the `where` clause.  Type constraints are expressed as type specifiers.  A type `T` can be assigned to a type argument `T'` with constraint `C` if `T` can be implicitly converted to `C`.  

Specifically, a type `T` is implicitly convertible to type `C` according to the rules of the [Developer's Guide, section 4.9](https://cql.hl7.org/03-developersguide.html#conversion-precedence).  The type coercion from `T` to `C` must be convertible with a precedence of 6 (Implicit Conversion to Class Type) or lower.

In the above example, this constraint indicates that Interval<T> can only be created for T that is one of the types named in the Choice<> type constraint: Integer, Long, Decimal, Quantity, DateTime, Date, and Time.  This is already enforced by existing tooling, but it is done at the tooling level because `Interval` and `List` types are not declared in the System model for ELM R1.

The grammar rule for this type definition would be:
```
genericTypeDefinition:
	'define' 'generic' 'type' (qualifiedIdentifier) '<' (
		typeParameter (',' typeParameter)*
	) '>' baseTypeSpecifier? (
		typeParameterConstraint (',' typeParameterConstraint)*
	) typeElements?;
```


