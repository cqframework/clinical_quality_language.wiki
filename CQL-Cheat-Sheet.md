# Foundation of CQL

CQL is a Health Level 7 Standard for the expression of clinical knowledge.  

## Syntax

### [**Declarations**](https://cql.hl7.org/02-authorsguide.html#declarations)

Constructs expressed within CQL are packaged in containers called libraries. Each library allows a set of declarations to provide information about the library as well as to define constructs that will be available within the library.

1) [Library syntax](https://cql.hl7.org/02-authorsguide.html#library) -The `library` declaration specifies both the name of the library and optional version

>library AlphoraCommon version ‘2’

2) [Using syntax](https://cql.hl7.org/02-authorsguide.html#data-models) - A CQL library can reference zero or more data models using declarations via the `using` syntax. These data models define the structures that can be used within retrieval expressions in the library.

>using FHIR version '4.0.1'

3) [Include syntax](https://cql.hl7.org/02-authorsguide.html#libraries) - A CQL library can reference zero or more other CQL libraries with the `include` declarations. 

>include FHIRCommon called FC

4) [Parameter syntax](https://cql.hl7.org/02-authorsguide.html#parameters) -  CQL library can define zero or more parameters usint the `parameter` declaration. A parameter includes an alias name for a default value or data type that can be used throughout the code by that alias value.

>parameter MeasurementPeriod default Interval[@2013-01-01, @2014-01-01)

>parameter MeasurementPeriod Interval<DateTime>

5) [Context syntax](https://cql.hl7.org/02-authorsguide.html#context)- The `context` declaration defines the scope of data available to statements within the language. When no context is specified in the library, and the model has not declared a default context, the default context is Unfiltered. By contrast, if the Unfiltered context is used, the results of any given retrieve will not be limited to a particular context.

>context Patient, context Practitioner, context Unfiltered

6) [Value Sets & Code Systems](https://cql.hl7.org/02-authorsguide.html#terminology)\- `Value Sets and Code Systems` are declared before they are referenced within the CQL code.

>valueset "Acute Pharyngitis": 'urn:oid:2.16.840.1.113883.3.464.1003.102.12.1011'

  

### [**Retrieve syntax**](https://cql.hl7.org/02-authorsguide.html#retrieve)

The retrieve expression is the central construct for accessing clinical information within CQL. The retrieve in CQL has two main parts: first, the type part and second, the filter part.

1) [the type part](https://cql.hl7.org/02-authorsguide.html#clinical-statement-structure) : identifies the type of data that is to be retrieved

>[Encounter]

2) [the filter part](https://cql.hl7.org/02-authorsguide.html#filtering-with-terminology) : the retrieve expression allows the results to be filtered using terminology, including value sets, code systems, or by specifying a single code.

>[Condition: "Acute Pharyngitis"\] where Acute Pharyngitis is the value set.

3) [function](https://cql.hl7.org/02-authorsguide.html#statements) : A function in CQL is a named expression that is allowed to take any number of arguments. A function can be invoked directly by name. A colon must end the quoted identifier.


```
define "Inpatient Encounters": 
[Encounter: class = "Inpatient Encounter"]
```
  

### [**Alias functionality**](https://cql.hl7.org/02-authorsguide.html#queries)

A query construct often begins by introducing an alias for the primary source.

 
``` 
["Encounter": "Inpatient"] E

where E.period during "Measurement Period"
```

  

### [**Full Query Syntax**](https://cql.hl7.org/02-authorsguide.html#full-query)

The clauses described in the clauses section later must appear in the correct order in order to specify a valid CQL query. The general order of clauses is:

```
<primary-source> <alias>

<with-or-without-clauses>

<where-clause>

<return-clause>

<sort-clause>

```
  

### [**Quotation Syntax**](https://cql.hl7.org/19-l-cqlsyntaxdiagrams.html#identifier) 

Strings have single quotes 
> ‘John Doe’, ‘g/dl’

Codes have single quotes 
> ‘male’

Codeable Concepts have double quotes 
>“Marital Status - Married”

Value sets have double quotes 
>“SNOMED CT”

Functions have double quotes 
> “Inpatient Encounters”

  

  

### [**Bracket Syntax**](https://cql.hl7.org/19-l-cqlsyntaxdiagrams.html#identifier)

1. Intervals use [] and ()

> Interval \[ 3,5) == >=3, >5

> Interval (3,5) == >3,>5

> Interval (3,5\]== >3, <=5

2.  Lists and Tuples use {}

> {1,2,3} union {3,4,5}

```
define "Info": 

Tuple { Name: 'Patrick', DOB: @2014-01-01 }

```

  

  

## Type of Queries

### [**Single-source queries**](https://cql.hl7.org/03-developersguide.html#queries-1) 

CQL provides single-source queries to allow for the retrieval of data from a single source. The query in the example below returns "Ambulatory/ED Visit" encounters performed where the patient also has a condition of "Acute Pharyngitis" that overlaps after the period of the encounter. It will only return Encounters. It will only return the object that comes ahead of the “with”. 



```
define Encounter Ambulatory
[Encounter: "Ambulatory/ED Visit"] E

with [Condition: "Acute Pharyngitis"] P

such that P.onsetDateTime during A.period

and P.abatementDate after end of A.period

```  

  

  

### [**Multi-source queries**](https://cql.hl7.org/03-developersguide.html#multi-source-queries) 

CQL provides multi-source queries to allow for the simple expression of complex relationships between different sets of data. In Multi-source queries multiple objects are returned.

```

define "Encounters with Warfarin and Parenteral Therapies":

from "Encounters" E,

"Warfarin Therapy" W,

"Parenteral Therapy" P

where W.effectiveTime starts during E.period and P.effectiveTime starts during E.period

```

## Expressions

### [**Conditional expressions**](https://cql.hl7.org/03-developersguide.html#conditional-expressions)

CQL provides two flavors of conditional expressions, the `if` expression, and the `case` expression.

1) If expression: It allows one single condition to be selected

>if Count(X) > 0 then X\[1\] else 0

2) Case expression : It allows multiple conditions to be tested.

```
case

        when X > Y then X

        when Y > X then Y

         else 0

      End

```

## Values

 [](https://cql.hl7.org/02-authorsguide.html#simple-values) 

### [**Simple values**](https://cql.hl7.org/02-authorsguide.html#simple-values) 

1. [Boolean](https://cql.hl7.org/02-authorsguide.html#boolean) 

> True/False

2. [Integer](https://cql.hl7.org/02-authorsguide.html#integer)

 > 16, -28

3. [Decimal](https://cql.hl7.org/02-authorsguide.html#decimal) 

> 100.015

4. [String](https://cql.hl7.org/02-authorsguide.html#string) 

> “pending” , “active” “complete”

5. [Date](https://cql.hl7.org/02-authorsguide.html#date-datetime-and-time) 

> @2014-01-25

6. [DateTime](https://cql.hl7.org/02-authorsguide.html#date-datetime-and-time)

 > @2014-01-25T14:30:14.559
 
 7. [Time](https://cql.hl7.org/02-authorsguide.html#date-datetime-and-time) 
 
 > @T12:00

  

### [**Clinical Values**](https://cql.hl7.org/02-authorsguide.html#clinical-values)

1. [Quantities](https://cql.hl7.org/02-authorsguide.html#quantities) 

> 3 months

2. [Ratio](https://cql.hl7.org/02-authorsguide.html#ratios) 
> 5'mg' : 10 'mL'

3. [Code](https://cql.hl7.org/02-authorsguide.html#code) 

> code "Blood pressure": '55284-4' from "LOINC" display 'Blood pressure'

4. [Tuples](https://cql.hl7.org/02-authorsguide.html#structured-values-tuples) 

```
define "PatientExpression": 

Patient { Name: 'Patrick', DOB: @2014-01-01 }

```

5. [Missing Information](https://cql.hl7.org/02-authorsguide.html#missing-information)
>  Null

6. [List Values](https://cql.hl7.org/02-authorsguide.html#list-values) 

>{ 1, 2, 3, 4, 5 }

7. [Interval values](https://cql.hl7.org/02-authorsguide.html#interval-values) 

> Interval\[3, 5)

  

## Query Clauses  

[**Where clause where exists + where not exists + exists**](https://cql.hl7.org/02-authorsguide.html#filtering) to filter retrieved data 

```
define "Inpatient Encounters":

["Encounter": "Inpatient"] Encounter

where Encounter.period during "Measurement Period"
```
```
define "Quantitative Laboratory Encounters ":

[Encounter] E

where exists ( ["Observation"] O)

```
```

define "Encounter Without Procedure ":

[Encounter] E

where not exists

( [Procedure] P

where P.performed as dateTime during E.period )

```
```

define "Had chest CT in past year":

exists ("Chest CT procedure" P

where FC.ToInterval(P.performed) ends 1 year or less before Today() )

```  

  

[**With/Without clause + such that**](https://cql.hl7.org/02-authorsguide.html#sorting) : to define relationships with other data. When multiple with or without clauses appear in a single query, the result will only include elements that meet the “such that” conditions for all the relationship clauses.

```
define "Inpatient Encounters":

[Encounter": "Inpatient"] Encounter

with/without ["Observation": "Streptococcus Test"] Lab Test

such that Observation.issued during Encounter.period

```  

[**Return clause**](https://cql.hl7.org/02-authorsguide.html#shaping) : determines the overall shape of the query result.

```
define "Inpatient Encounters":

[Encounter: "Inpatient"] Encounter

return Encounter.period

```

  
[**Sort clause**](https://cql.hl7.org/02-authorsguide.html#sorting): to order the results ascending or descending.

```
define "Performed Encounters":

["Encounter,Performed" : "Inpatient"]Encounter

sort by start/end of period.

```

[**Let clause**](https://cql.hl7.org/03-developersguide.html): to help introduce content that can be referenced within the scope of the query, they do not impact the type of the result unless referenced within a return clause.

```
define "Medication Ingredients":

"Medications" M

let ingredients: GetIngredients(M.rxNormCode)

return ingredients

```

[**Aggregate clause**](https://cql.hl7.org/03-developersguide.html): determines the overall result of the query. 

```
define FactorialOfFive:

({ 1, 2, 3, 4, 5 }) Num

aggregate Result starting 1: Result * Num

```

  

  

  

## Basic Operators

### [**Indexing**](https://cql.hl7.org/03-developersguide.html#string-operators)  
Indexes are 0 based, index 1, is index 0

```
define "FirstInpatientEncounter":

return (Encounter [0])

```  

### [**Arithmetic Operators**](https://cql.hl7.org/02-authorsguide.html#arithmetic-operators)
CQL provides a complete set of arithmetic operations for expressing computational logic.

- Addition + , Subtraction - , Multiply \* , Divide /

- Truncate () – round the value backwards

- Round () - round the value frontwards

- Floor () - round to the greatest integer less than a decimal

- Ceiling () - round to the least integer greater than a decimal

- Convert ()

> convert 5000 ‘g’ to ‘kg’.

- Count ()
>Count ({1, 2, 3, 4, 5})

- Sum() 
>Sum({1,2,3,4} – returns the sum of values

- Indexing
> Index Of ({'a', 'b', 'c’}, 'b') will return 1

  
### [**List computation tools**](https://cql.hl7.org/02-authorsguide.html#list-operators)

1. [Operating on Lists](https://cql.hl7.org/02-authorsguide.html#interval-values)

>singleton from { 1 }

if a list contains a single element, the singleton from operator can be used to extract it.

> IndexOf({'a', 'b', 'c' }, 'b')

 to obtain the index of a value within the list

>Count({ 1, 2, 3, 4, 5 }) 

to obtain the number of elements in a list

> { 1, 2, 3, 4, 5 } contains 4 OR 4 in { 1, 2, 3, 4, 5 } 

Membership in lists can be determined using the in operator and its inverse, contains

> exists ( { 1, 2, 3, 4, 5 } )

To test whether a list contains any elements


> First({ 1, 2, 3, 4, 5 })

The First and Last operators can be used to retrieve the first and last elements of a list.

2.  [Comparing Lists](https://cql.hl7.org/02-authorsguide.html#comparing-lists)

`includes`, `includes in`, `properly includes` and `properly included in` are tools we can use to compare lists

> { 1, 2, 3 } includes { 1, 2, 3 }

Will return true or false. 



3.  [Computing Lists](https://cql.hl7.org/02-authorsguide.html#computing-lists)

> Distinct {1,2,3,4,4}

To eliminate duplicates.

>  {1,2,3} union {3,4,5}

To combine lists and remove duplicates.

> {1,2,3} intersection {3,4,5}

To only return the value that is intersecting.

>  flatten { { 1, 2, 3 }, { 3, 4, 5 } }

The flatten operation can flatten lists of lists

4. [Aggregate Operators](https://cql.hl7.org/02-authorsguide.html#aggregate-operators)

> Count(\[Encounter\])

This would return the number of encounters in the list

> Sum({ 1, 2, 3, 4, 5 })

This would return the sum of the values in the list i.e 15
   
    

### [**Date Time Operators**](https://cql.hl7.org/02-authorsguide.html#datetime-operators)

1. [Comparing Dates and Times](https://cql.hl7.org/02-authorsguide.html#comparing-dates-and-times) - Using comparison operators on dates

>@2014-01 -31<@2014-02-01

results in a true or false

2. [Extracting Date and Time Components](https://cql.hl7.org/02-authorsguide.html#extracting-date-and-time-components) - 

>date from / time from /year from @2014-01-25T14:30:14

converts to only date/time/year.

3.  [Date Time Arithmetic](https://cql.hl7.org/02-authorsguide.html#datetime-arithmetic) -

> Today() - 1 year

where we are subtracting 1 year out of todays date to return the date 1 year back from now

4.  [Computing Durations and Differences](https://cql.hl7.org/02-authorsguide.html#computing-durations-and-differences) -

>Duration in months between @2014 - 01 - 31 and @2014-02-01

5. [Current Time Date Operators](https://cql.hl7.org/02-authorsguide.html#constructing-datetime-values)

>Now (): Current date time

>Today (): Current Date

>Time of Day (): Current Time

  

### [**Interval tools**](https://cql.hl7.org/02-authorsguide.html#timing-and-interval-operators)
CQL supports the representation of intervals, or ranges, of values of various types.

1. [General Interval Operators](https://cql.hl7.org/02-authorsguide.html#operating-on-intervals) - `contains`, `start of`, `end of`,` point from` , `width of`

>point from Interval\[3, 3\]

>width of Interval\[3, 5]

2. [Comparing Intervals](https://cql.hl7.org/02-authorsguide.html#comparing-intervals) \- the comparison between two interval values using a complete set of operations. This includes `same as`, `before`, `meets before`, `overlaps before` among others.

>X same as Y

>Interval \[3,5) includes all numbers >=3 and <5

>Start/width/end of the interval \[3,5\]

3. [Timing operators on Intervals](https://cql.hl7.org/02-authorsguide.html#timing-relationships)

-  `same year as`

>Date(2014) same year as Date(2014, 7, 11)

- `during `

```
["Encounter": "Inpatient"]

where Encounter.period during "Measurement Period"

```

- `before/after`

>Date(2014,4) same month or before/after Date(2014, 7, 11)

- `within`

>starts within 3 days of start (2014, 7, 11)

- `overlaps` 

```
[Condition: "Other Female Reproductive Conditions"] C

where Interval[C.onsetDateTime, C.abatementDate] overlaps MeasurementPeriod

```

4. [Computing Intervals](https://cql.hl7.org/02-authorsguide.html#computing-intervals)\- Using `union`, `intersect,` `except` to compute intervals

>Interval\[1, 3\] union Interval\[3, 6\]

5. [Date Time Intervals](https://cql.hl7.org/02-authorsguide.html#datetime-intervals) 

>Interval\[Date(2014), Date(2015, 1, 1)\]

  

### [**Comparison Operators**](https://cql.hl7.org/02-authorsguide.html#comparison-operators)

 Can be used on numbers, strings, integers, dates, decimals

- Equality `=`
- Inequality `!=`
- Greater than `>`
- Less than `<`
- Greater than or equal `>=`
- Less than or equal `<=`
- Equivalent `~`
-  Inequivalent `!~`
>4 >= 2 and 4 <= 8

  

  

### [**Logical Operators**](https://cql.hl7.org/02-authorsguide.html#logical-operators)

Include `and`, `is`, `in`, `as`, `or`, `not`

>AgeInYears() >= 18 and AgeInYears() < 24

```
define TestPrimitives:

Patient P

where P.gender.value = 'male'

and P.active.value is true

and P.maritalStatus in "Marital Status"

```

```

define "Former smoker observation":

"Most recent smoking status observation" O

where (O.value as CodeableConcept) ~ "Former Smoker"

```

```
define "Absence of Cervix":

[Procedure: "Hysterectomy with No Residual Cervix"] NoCervixProcedure

where FC.ToInterval(NoCervixProcedure.performed) ends on or before end of "Measurement Period" 
and NoCervixProcedure.status = 'completed'

```

  

  

### [**Nullological Operators**](https://cql.hl7.org/03-developersguide.html#nullological-operators)

1.  Null Test is used to test whether an expression is `null`

>X is null , X is not null

2. `Coalesce` operator is used to return the first non-null expression among two or more expressions

>Coalesce(X, Y, Z)

  

### [**String Operators**](https://cql.hl7.org/03-developersguide.html#string-operators)

1. `Length` Operator is used to determine the length of string 

>Length(X)

2. `Position` Operator is used to determine the position of a string and will return the index of the string

>PositionOf('cde', 'abcdefg')

3. `Combine` operator is used to combine a list of strings

>Combine({ 'ab', 'cd', 'ef' })

4. `Split` Operator is used to split a list of strings

>Split('completed;refused;pending', ';') returns { 'completed', 'refused', 'pending' }

  

## Gotchas

1.  Sort clauses don’t require usage of an alias. We don’t need to say E.sort by length of stay.

```
[Encounter: "Inpatient"] E

return Tuple { id: E.identifier, lengthOfStay: duration in days of E.period }

sort by lengthOfStay

 ```

2.  Retrieve query default behavior is to return distinct data.
Eg. if the query is to retrieve all blood pressure observations and if there are two blood pressure observations on the same date, only one observation will be returned. The all operator should be used to undo the default distinct behavior.
Eg. If two encounters have the same value for lengthOfStay, that value will only appear once in the result unless the all keyword is used

 ```
[Encounter: "Inpatient"] E

return all E.lengthOfStay

```
3.  Equality and Equivalence 

-  Note the use of the equivalent operator (~) rather than equality (=). For codes, equivalence merely tests if the code system and code are the same, but does not check the code system version.

- String Equality is cap sensitive 

>('Abel' = 'abel') is false

- String Equivalence ignores case, locale, and whitespace. 

>('Abel' = 'abel') is true

4.  The sum operator works only on a list of quantities or numbers not a list of values like Encounters
5.  Inclusive a.k.a closed boundaries are indicated with square brackets \[ \], and exclusive a.k.a open boundaries are indicated with parentheses ( ).

## Glossary

1.  [Declarations](https://cql.hl7.org/02-authorsguide.html#declarations) and [LIbraries](https://cql.hl7.org/03-developersguide.html#libraries-1)
2.  [Types of Queries](https://cql.hl7.org/02-authorsguide.html#queries) 
3.  [Values supported in CQL](https://cql.hl7.org/02-authorsguide.html#values)
4.  [Operations supported in CQL](https://cql.hl7.org/02-authorsguide.html#operations)

  

