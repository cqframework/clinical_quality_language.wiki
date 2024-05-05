# CQL Serialization

This page documents a proposed CQL serialization format using JSON serialization as specified in [rfc8259](https://www.rfc-editor.org/rfc/rfc8259).

## CQL Types

* Boolean
* Integer
* Long
* Decimal
* String
* Date
* DateTime
* Time
* Quantity
* Ratio
* Vocabulary
    * CodeSystem
    * ValueSet
* Code
* Concept
* Interval
* List
* Tuple

1. Any JSON-mapped primitive type can be represented directly as the JSON serialization:
    1. Boolean
    2. Integer
    3. Decimal (with the exception that a decimal SHALL be present)
    4. String
1. Any value can be represented as a _class value_:
    1. A JSON object with a nominated element `@type` that is the CQL type specifier for the type of the value
        1. For tuple types specifically, the @type element is optional, and if specified, does not have to be the full tuple type, it can be just "Tuple"
    1. For primitive types, a nominated element `value` that is the JSON-mapped primitive value, or a String that is the CQL literal for the value
    1. For structured types, the set of elements in the structure
    1. For Interval types, `low`, `lowClosed`, `high`, and `highClosed`
    1. For Ratio types, `numerator`, and `denominator`
    1. For Quantity types, `value` and `unit`

## Examples

### [Boolean](https://cql.hl7.org/09-b-cqlreference.html#boolean-1)

```cql
define CQLBooleanExample: true
```

```json
true
```

or as a class:

```json
{
  "@type": "System.Boolean",
  "value": true
}
```

### [Code](https://cql.hl7.org/09-b-cqlreference.html#code-1)

```cql
codesystem ExampleCodeSystem: 'http://hl7.org/fhir/uv/cql/CodeSystem/example'
code ExampleCode: 'example-code' from ExampleCodeSystem

define CQLCodeExample: ExampleCode
```

```json
{
  "@type": "System.Code",
  "code": "example-code",
  "system": "http://hl7.org/fhir/uv/cql/CodeSystem/example"
}
```

### [CodeSystem](https://cql.hl7.org/09-b-cqlreference.html#codesystem)

```cql
codesystem ExampleCodeSystem: 'http://hl7.org/fhir/uv/cql/CodeSystem/example'

define CQLCodeSystemExample: ExampleCodeSystem
```

```json
{
  "@type": "System.CodeSystem",
  "id": "http://hl7.org/fhir/uv/cql/CodeSystem/example",
  "name": "ExampleCodeSystem"
}
```

### [Concept](https://cql.hl7.org/09-b-cqlreference.html#concept-1)

```cql
codesystem ExampleCodeSystem: 'http://hl7.org/fhir/uv/cql/CodeSystem/example'
code ExampleCode: 'example-code' from ExampleCodeSystem
concept ExampleConcept: { ExampleCode }

define CQLConceptExample: ExampleConcept
```

```json
{
  "@type": "System.Concept",
  "codes": [
    {
      "@type": "System.Code",
      "code": "example-code",
      "system": "http://hl7.org/fhir/uv/cql/CodeSystem/example"
    }
  ]
}
```

### [Date](https://cql.hl7.org/09-b-cqlreference.html#date)

```cql
define CQLDateExample: @2024-01-01
```

```json
{
  "@type": "System.Date",
  "value": "@2024-01-01"
}
```

### [DateTime](https://cql.hl7.org/09-b-cqlreference.html#datetime)

```cql
define CQLDateTimeExample: @2024-01-01T10:30:00Z
```

```json
{
  "@type": "System.DateTime",
  "value": "@2024-01-01T10:30:00Z"
}
```

### [Decimal](https://cql.hl7.org/09-b-cqlreference.html#decimal-1)

```cql
define CQLDecimalExample: 10.0
```

```json
10.0
```

> NOTE: When rendered as a JSON-mapped primitive, decimal values SHALL include a decimal point

or as a structured value:

```json
{
  "@type": "System.Decimal",
  "value": 10.0
}
```

### [Long](https://cql.hl7.org/09-b-cqlreference.html#long-1)

```cql
define CQLLongExample: 10L
```

```json
{
  "@type": "System.Long",
  "value": 10
}
```

### [Integer](https://cql.hl7.org/09-b-cqlreference.html#integer-1)

```cql
define CQLIntegerExample: 10
```

```json
10
```

or as a class:

```json
{
  "@type": "System.Integer",
  "value": 10
}
```

### [Quantity](https://cql.hl7.org/09-b-cqlreference.html#quantity)

```cql
define CQLQuantityExample: 10 'mg'
```

```json
{
  "@type": "System.Quantity",
  "value": 10,
  "unit": "mg"
}
```

### [Ratio](https://cql.hl7.org/09-b-cqlreference.html#ratio)

```cql
define CQLRatioExample: 5 'mg' : 10 'mg'
```

```json
{
  "@type": "System.Ratio",
  "numerator":
    {
      "@type": "System.Quantity",
      "value": 5,
      "unit": "mg"
    },
  "denominator":
    {
      "@type": "System.Quantity",
      "value": 10,
      "unit": "mg"
    }
}
```

### [String](https://cql.hl7.org/09-b-cqlreference.html#string-1)

```cql
define CQLStringExample: 'John'
```

```json
"John"
```

or as a class:

```json
{
  "@type": "System.System",
  "value": "John"
}
```

### [Time](https://cql.hl7.org/09-b-cqlreference.html#time)

```cql
define CQLTimeExample: @T10:30:00
```

```json
{
  "@type": "System.Time",
  "value": "@T10:30:00"
}
```

### [ValueSet](https://cql.hl7.org/09-b-cqlreference.html#valueset)

```cql
valueset ExampleValueSet: 'http://hl7.org/fhir/uv/cql/ValueSet/example'

define CQLValueSetExample: ExampleValueSet
```

```json
{
  "@type": "System.ValueSet",
  "id": "http://hl7.org/fhir/uv/cql/ValueSet/example",
  "name": "ExampleValueSet"
}
```

### [Vocabulary](https://cql.hl7.org/09-b-cqlreference.html#vocabulary)

```cql
parameter ExampleVocabulary Vocabulary default ExampleValueSet

define CQLVocabularyExample: ExampleVocabulary
```

```json
{
  "@type": "System.Vocabulary",
  "id": "http://hl7.org/fhir/uv/cql/ValueSet/example",
  "name": "ExampleValueSet"
}
```

### Interval&lt;Date&gt;

```cql
define CQLDateIntervalExample: Interval[@2024-01-01, @2024-01-31]
```

```json
{
  "@type": "Interval<System.Date>",
  "low":
    {
      "@type": "System.Date",
      "value": "@2024-01-01"
    },
  "lowClosed": true
  "high":
    {
      "@type": "System.Date",
      "value": "@2024-01-31"
    },
  "highClosed": true
}
```

### Interval&lt;DateTime&gt;

```cql
define CQLDateTimeIntervalExample: Interval[@2024-01-01T10:30:00Z, @2024-01-31T10:30:00Z]
```

```json
{
  "@type": "Interval<System.DateTime>",
  "low":
    {
      "@type": "System.DateTime",
      "value": "@2024-01-01T10:30:00Z"
    },
  "lowClosed": true
  "high":
    {
      "@type": "System.DateTime",
      "value": "@2024-01-31T10:30:00Z"
    },
  "highClosed": true
}
```

### Interval&lt;Time&gt;

```cql
define CQLTimeIntervalExample: Interval[@T10:30:00, @T11:30:00]
```

```json
{
  "@type": "Interval<System.Time>",
  "low":
    {
      "@type": "System.Time",
      "value": "@T10:30:00"
    },
  "lowClosed": true
  "high":
    {
      "@type": "System.Time",
      "value": "@T11:30:00"
    },
  "highClosed": true
}
```

### Interval&lt;Integer&gt;

```cql
define CQLIntegerIntervalExample: Interval[5, 10]
```

```json
{
  "@type": "Interval<System.Integer>",
  "low": 5
  "lowClosed": true
  "high": 10
  "highClosed": true
}
```

### Interval&lt;Quantity&gt;

```cql
define CQLQuantityIntervalExample: Interval[5 'mg', 10 'mg']
```

```json
{
  "@type": "Interval<System.Quantity>",
  "low":
    {
      "@type": "System.Quantity",
      "value": 5.0,
      "unit": "mg"
    },
  "lowClosed": true
  "high":
    {
      "@type": "System.Quantity",
      "value": 10.0,
      "unit": "mg"
    },
  "highClosed": true
}
```

### List

```cql
define CQLListExample: { 1, 2, 3, 4, 5 }
```

```json
[ 1, 2, 3, 4, 5 ]
```

### Tuple

```cql
define CQLTupleExample: { X: 1, Y: 1 }
```

```json
{
  "X": 1,
  "Y": 1
}
```

### Choice List

```cql
define CQLChoiceListExample: List<Choice<Integer, Decimal>> { 1, 1.0 }
```

```json
[ 1, 1.0 ]
```

### Tuple List

```cql
define CQLTupleListExample: { { X: 1, Y: 1 }, { X: 1, Y: 2 }, { X: 1, Y: 3 } }
```

```json
[
  { "X": 1, "Y": 1 },
  { "X": 1, "Y": 2 },
  { "X": 1, "Y": 3 }
]
```

### Complex Tuple

```cql
define CQLComplexTupleExample: { id: 1, name: 'Patrick', address: { { street: '123 Spinning Ave', city: 'Dayton', state: 'OH' } } }
```

```json
{
  "id": 1,
  "name": "Patrick",
  "address": [
    {
      "street": "123 Spinning Ave",
      "city": "Dayton",
      "state": "OH"
    }
  ]
}
```

### Complex Tuple List

```cql
define CQLComplexTupleExample: { id: 1, name: 'Patrick', address: { { street: '123 Spinning Ave', city: 'Dayton', state: 'OH' } } }
define CQLComplexTupleListExample: { CQLComplexTupleExample }
```

```json
[
  {
    "id": 1,
    "name": "Patrick",
    "address": [
      {
        "street": "123 Spinning Ave",
        "city": "Dayton",
        "state": "OH"
      }
    ]
  }
]
```

### Empty List

```cql
define CQLComplexTupleExample: { id: 1, name: 'Patrick', address: { { street: '123 Spinning Ave', city: 'Dayton', state: 'OH' } } }
define CQLComplexTupleListExample: { CQLComplexTupleExample }
define CQLEmptyListExample: CQLComplexTupleListExample E where false
```

```json
[ ]
```

