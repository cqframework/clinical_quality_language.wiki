# Foundation of CQL

CQL is a Health Level 7 Standard for the expression of clinical knowledge.  

## Syntax

### [**Declarations**](https://cql.hl7.org/02-authorsguide.html#declarations)

Constructs expressed within CQL are packaged in containers called libraries. Each library allows a set of declarations to provide information about the library as well as to define constructs that will be available within the library.

1) [Library syntax](https://cql.hl7.org/02-authorsguide.html#library) -The library declaration specifies both the name of the library and optional version

_Eg. library AlphoraCommon version ‘2’_

2) [Using syntax](https://cql.hl7.org/02-authorsguide.html#data-models) - A CQL library can reference zero or more data models using declarations via the “using” syntax. These data models define the structures that can be used within retrieval expressions in the library.

_Eg. using FHIR version '4.0.1'_

3) [Include syntax](https://cql.hl7.org/02-authorsguide.html#libraries) - A CQL library can reference zero or more other CQL libraries with the “include” declarations. 

_Eg. include FHIRCommon called FC_

4) [Parameter syntax](https://cql.hl7.org/02-authorsguide.html#parameters) -  CQL library can define zero or more parameters. A parameter includes an alias name for a default value or data type that can be used throughout the code by that alias value.

_Eg. parameter MeasurementPeriod default Interval\[@2013-01-01, @2014-01-01)_

_parameter MeasurementPeriod Interval<DateTime>_

5) [Context syntax](https://cql.hl7.org/02-authorsguide.html#context) \- The context declaration defines the scope of data available to statements within the language. When no context is specified in the library, and the model has not declared a default context, the default context is Unfiltered. By contrast, if the Unfiltered context is used, the results of any given retrieve will not be limited to a particular context.

_Eg. context Patient, context Practitioner, context Unfiltered_

6) [Value Sets & Code Systems](https://cql.hl7.org/02-authorsguide.html#terminology)\- Value Sets and Code Systems are declared before they are referenced within the CQL code.

_Eg. valueset "Acute Pharyngitis": 'urn:oid:2.16.840.1.113883.3.464.1003.102.12.1011'_

  

### [**Retrieve syntax**](https://cql.hl7.org/02-authorsguide.html#retrieve)

The retrieve expression is the central construct for accessing clinical information within CQL. The retrieve in CQL has two main parts: first, the type part and second, the filter part.

1) [the type part](https://cql.hl7.org/02-authorsguide.html#clinical-statement-structure) : identifies the type of data that is to be retrieved

_Eg. \[Encounter\]_

2) [the filter part](https://cql.hl7.org/02-authorsguide.html#filtering-with-terminology) : the retrieve expression allows the results to be filtered using terminology, including value sets, code systems, or by specifying a single code.

_Eg. \[Condition: "Acute Pharyngitis"\] where Acute Pharyngitis is the value set._

3) [function](https://cql.hl7.org/02-authorsguide.html#statements) : A function in CQL is a named expression that is allowed to take any number of arguments. A function can be invoked directly by name. A colon must end the quoted identifier.

_Eg., define "Inpatient Encounters": \[Encounter: class = "Inpatient Encounter"\]_

  

### [**Alias functionality**](https://cql.hl7.org/02-authorsguide.html#queries)

A query construct often begins by introducing an alias for the primary source.

_Eg. \["Encounter": "Inpatient"\] E_

_where E.period during "Measurement Period"_

  

### [**Full Query Syntax**](https://cql.hl7.org/02-authorsguide.html#full-query)

The clauses described in the clauses section later must appear in the correct order in order to specify a valid CQL query. The general order of clauses is:

<primary-source> <alias>

<with-or-without-clauses>

<where-clause>

<return-clause>

<sort-clause>

  

### [**Quotation Syntax**](https://cql.hl7.org/19-l-cqlsyntaxdiagrams.html#identifier) 

Strings have single quotes _Eg ‘John Doe’, ‘g/dl’_

Codes have single quotes _Eg ‘male’_

Codeable Concepts have double quotes _Eg “Marital Status - Married”_

Value sets have double quotes _Eg “SNOMED CT”,_

Functions have double quotes _Eg “Inpatient Encounters”_

  

  

### [**Bracket Syntax**](https://cql.hl7.org/19-l-cqlsyntaxdiagrams.html#identifier)

1. Interval

_Eg. Interval \[ 3,5) == >=3, >5, Interval (3,5) == >3,>5, Interval (3,5\]== >3, <=5_

2.  Lists and Tuples use {}

_Eg. {1,2,3} union {3,4,5}_

_Eg.  define "Info": Tuple { Name: 'Patrick', DOB: @2014-01-01 }_

  

  

## Type of Queries

### [**Single-source queries**](https://cql.hl7.org/03-developersguide.html#queries-1) 

CQL provides single-source queries to allow for the retrieval of data from a single source. The query in the example returns "Ambulatory/ED Visit" encounters performed where the patient also has a condition of "Acute Pharyngitis" that overlaps after the period of the encounter. It will only return Encounters. It will only return the object that comes ahead of the “with”. 

_Eg. \[Encounter: "Ambulatory/ED Visit"\] E_

_with \[Condition: "Acute Pharyngitis"\] P_

_such that P.onsetDateTime during A.period_

_and P.abatementDate after end of A.period_

  

  

  

### [**Multi-source queries**](https://cql.hl7.org/03-developersguide.html#multi-source-queries) 

CQL provides multi-source queries to allow for the simple expression of complex relationships between different sets of data. In Multi-source queries multiple objects are returned.

_Eg. define "Encounters with Warfarin and Parenteral Therapies":_

_from "Encounters" E,_

_"Warfarin Therapy" W,_

_"Parenteral Therapy" P_

_where W.effectiveTime starts during E.period and P.effectiveTime starts during E.period_

  

## Expressions

### [**Conditional expressions**](https://cql.hl7.org/03-developersguide.html#conditional-expressions)

CQL provides two flavors of conditional expressions, the if expression, and the case expression.

1) If expression: It allows one single condition to be selected

_Eg. if Count(X) > 0 then X\[1\] else 0_

2) Case expression : It allows multiple conditions to be tested.

_Eg. case_

        _when X > Y then X_

        _when Y > X then Y_ 

         _else 0_ 

      _End_

  

## Values

 [](https://cql.hl7.org/02-authorsguide.html#simple-values) 

### [**Simple values**](https://cql.hl7.org/02-authorsguide.html#simple-values) 

[Boolean](https://cql.hl7.org/02-authorsguide.html#boolean) _Eg. True/False_, [Integer](https://cql.hl7.org/02-authorsguide.html#integer), _Eg. 16, -28_  [Decimal](https://cql.hl7.org/02-authorsguide.html#decimal) _Eg 100.015_, [String](https://cql.hl7.org/02-authorsguide.html#string) _Eg. “pending” , “active” “complete”_, [Date](https://cql.hl7.org/02-authorsguide.html#date-datetime-and-time) _Eg. @2014-01-25_ , [DateTime](https://cql.hl7.org/02-authorsguide.html#date-datetime-and-time) _Eg. @2014-01-25T14:30:14.559,_ [Time](https://cql.hl7.org/02-authorsguide.html#date-datetime-and-time) _Eg. @T12:00_

  

### [**Clinical Values**](https://cql.hl7.org/02-authorsguide.html#clinical-values)

[Quantities](https://cql.hl7.org/02-authorsguide.html#quantities) _Eg_. _3 months,_ [Ratio](https://cql.hl7.org/02-authorsguide.html#ratios) _Eg. 5 'mg' : 10 'mL',_ [Code](https://cql.hl7.org/02-authorsguide.html#code) _Eg. code "Blood pressure": '55284-4' from "LOINC" display 'Blood pressure',_ [Tuples](https://cql.hl7.org/02-authorsguide.html#structured-values-tuples) _Eg. define "PatientExpression": Patient { Name: 'Patrick', DOB: @2014-01-01 },_ [Missing Information](https://cql.hl7.org/02-authorsguide.html#missing-information) _Eg Null_ [List Values](https://cql.hl7.org/02-authorsguide.html#list-values) _Eg { 1, 2, 3, 4, 5 }_ [Interval values](https://cql.hl7.org/02-authorsguide.html#interval-values) _Eg. Interval\[3, 5)_

  

## Query Clauses  

[**Where clause where exists + where not exists + exists**](https://cql.hl7.org/02-authorsguide.html#filtering) **\+ **to filter retrieved data 

_Eg._ \[_"Encounter": "Inpatient"\]_

_where Encounter.period during_ "_Measurement Period"_

_Eg, define "Quantitative Laboratory Encounters (3)":_

_\[Encounter\] E_

_where exists ( \["Observation"\] O)_

_Eg. define "Encounter Without Procedure (2)":_

_\[Encounter\] E_

_where not exists_

_( \[Procedure\] P_

_where P.performed as dateTime during E.period )_

_Eg. define "Had chest CT in past year":_

_exists ("Chest CT procedure" P_

_where FC.ToInterval(P.performed) ends 1 year or less before Today() )_

  

  

[**With/Without clause + such that**](https://cql.hl7.org/02-authorsguide.html#sorting) : to define relationships with other data. When multiple with or without clauses appear in a single query, the result will only include elements that meet the “such that” conditions for all the relationship clauses.

_Eg.,_ **_\["_**_Encounter": "Inpatient"\] Encounter_

        _with/without \["Observation": "Streptococcus Test"\] Lab Test_

       _such that Observation.issued during Encounter.period_

  

[**Return clause**](https://cql.hl7.org/02-authorsguide.html#shaping) : determines the overall shape of the query result.

_Eg._ \[_Encounter: "Inpatient"\] Encounter_

        _return Encounter.period_

  
[**Sort clause**](https://cql.hl7.org/02-authorsguide.html#sorting): to order the results ascending or descending.

_Eg. \["Encounter,Performed" : "Inpatient"\]Encounter_

_sort by start/end of period._

  

[**Let clause**](https://cql.hl7.org/03-developersguide.html): to help introduce content that can be referenced within the scope of the query, they do not impact the type of the result unless referenced within a return clause.

_Eg. "Medications" M_

_let ingredients: GetIngredients(M.rxNormCode)_

_return ingredients_

  

[**Aggregate clause**](https://cql.hl7.org/03-developersguide.html): determines the overall result of the query. 

_Eg. define FactorialOfFive:_ 

        _({ 1, 2, 3, 4, 5 }) Num_ 

        _aggregate Result starting 1: Result \* Num_

  

  

  

## Basic Operators

### [**Indexing**](https://cql.hl7.org/03-developersguide.html#string-operators)  
Indexes are 0 based, index 1, is index 0

_Eg. define "FirstInpatientEncounter":_

_return (Encounter \[0\])_

  

### [**Arithmetic Operators**](https://cql.hl7.org/02-authorsguide.html#arithmetic-operators)
CQL provides a complete set of arithmetic operations for expressing computational logic.

- Addition + , Subtraction - , Multiply \* , Divide /

- Truncate () – round the value backwards

- Round () - round the value frontwards

- Floor () - round to the greatest integer less than a decimal

- Ceiling () - round to the least integer greater than a decimal

- Convert () – _Eg. convert 5000 ‘g’ to ‘kg’._

- Count ()- _Eg. Count ({1, 2, 3, 4, 5})_

- Sum ({1,2,3,4} – returns the sum of values

- Indexing - _Eg. _Index Of ({'a', 'b', 'c’}, 'b')_ will return 1

  
### [**List computation tools**](https://cql.hl7.org/02-authorsguide.html#list-operators)

1. [Operating on Lists](https://cql.hl7.org/02-authorsguide.html#interval-values)

-   singleton _from { 1 }, if a list contains a single element, the singleton from operator can be used to extract it._
-  _IndexOf({'a', 'b', 'c' }, 'b')_ to obtain the index of a value within the list
-  _Count({ 1, 2, 3, 4, 5 })_  to obtain the number of elements in a list
-  _{ 1, 2, 3, 4, 5 } contains 4_ OR _4 in { 1, 2, 3, 4, 5 }_ Membership in lists can be determined using the in operator and its inverse, contains
-  _exists ( { 1, 2, 3, 4, 5 } )_ to test whether a list contains any elements
-  _First({ 1, 2, 3, 4, 5 })_ The First and Last operators can be used to retrieve the first and last elements of a list.

2.  [Comparing Lists](https://cql.hl7.org/02-authorsguide.html#comparing-lists)

-   _{ 1, 2, 3 } includes { 1, 2, 3 }_ Will return true or false. 
Includes , includes in, properly includes and properly included in are other similar tools.

3.  [Computing Lists](https://cql.hl7.org/02-authorsguide.html#computing-lists)

-  _Distinct {1,2,3,4,4}_ To eliminate duplicates.
-  _{1,2,3} union {3,4,5}_ To combine lists and remove duplicates.
-  _{1,2,3} intersection {3,4,5}_ To only return the value that is intersecting.
-  _flatten { { 1, 2, 3 }, { 3, 4, 5 } }_ The flatten operation can flatten lists of lists

4. [Aggregate Operators](https://cql.hl7.org/02-authorsguide.html#aggregate-operators)

-  _Count(\[Encounter\])_ This would return the number of encounters in the list
-  _Sum({ 1, 2, 3, 4, 5 })_ This would return the sum of the values in the list i.e 15\
   
    

### [**Date Time Operators**](https://cql.hl7.org/02-authorsguide.html#datetime-operators)

1. [Comparing Dates and Times](https://cql.hl7.org/02-authorsguide.html#comparing-dates-and-times) - Using comparison operators on dates

_Eg._ @_2014 - 01 - 31 <  @2014-02-01_ results in a true or false

2. [Extracting Date and Time Components](https://cql.hl7.org/02-authorsguide.html#extracting-date-and-time-components) - 

_Eg. date from / time from /year from @2014-01-25T14:30:14_ converts to only date/time/year.

3.  [Date Time Arithmetic](https://cql.hl7.org/02-authorsguide.html#datetime-arithmetic) -

_Eg. Today() - 1 year_ , where we are subtracting 1 year out of todays date to return the date 1 year back from now

4.  [Computing Durations and Differences](https://cql.hl7.org/02-authorsguide.html#computing-durations-and-differences) -

_Eg. Duration in months between @2014 - 01 - 31 and @2014-02-01_

5. [Current Time Date Operators](https://cql.hl7.org/02-authorsguide.html#constructing-datetime-values)

_Eg. Now (): Current date time_

_Eg. Today (): Current Date_

_Eg. Time of Day (): Current Time_

  

### [**Interval tools**](https://cql.hl7.org/02-authorsguide.html#timing-and-interval-operators)
CQL supports the representation of intervals, or ranges, of values of various types.

1. [General Interval Operators](https://cql.hl7.org/02-authorsguide.html#operating-on-intervals) - contains, start of, end of, .high, point from , width of

_Eg. point from Interval\[3, 3\]_

_width of Interval\[3, 5)_

2. [Comparing Intervals](https://cql.hl7.org/02-authorsguide.html#comparing-intervals) \- the comparison between two interval values using a complete set of operations.

_Eg. X same as Y_

_Eg. Interval \[3,5) includes all numbers >=3 and <5_

_Eg. Start/width/end of the interval \[3,5\]_

3. [Timing operators on Intervals](https://cql.hl7.org/02-authorsguide.html#timing-relationships)

-  same year as 

_Eg. Date(2014) same year as Date(2014, 7, 11)_

- during 

_Eg. \["Encounter": "Inpatient"\]_
_where Encounter.period during "Measurement Period"_

- before/after 

_Eg. Date(2014,_
_- same month or before/after Date(2014, 7, 11)_

- within 

_Eg. starts within 3 days of start (2014, 7, 11)_

-  overlaps 

_Eg. \[Condition: "Other Female Reproductive Conditions"\] C_ 
 _where Interval\[C.onsetDateTime, C.abatementDate\] overlaps MeasurementPeriod_

4. [Computing Intervals](https://cql.hl7.org/02-authorsguide.html#computing-intervals)\- Using union, intersect, except to compute intervals

_Eg. Interval\[1, 3\] union Interval\[3, 6\]_

5. [Date Time Intervals](https://cql.hl7.org/02-authorsguide.html#datetime-intervals) 

_Eg. Interval\[Date(2014), Date(2015, 1, 1)\]_

  

### [**Comparison Operators**](https://cql.hl7.org/02-authorsguide.html#comparison-operators)

 Can be used on numbers, strings, integers, dates, decimals

Equality =, Inequality !=, Greater than >, Less than <, Greater than or equal >=, Less than or equal

<=, Equivalent ~, Inequivalent !~ _Eg. 4 >= 2 and 4 <= 8_

  

  

### [**Logical Operators**](https://cql.hl7.org/02-authorsguide.html#logical-operators)

Include and, is, in, as, or, not

  

_Eg. AgeInYears() >= 18 and AgeInYears() < 24_

_E.g, define TestPrimitives:_

_Patient P_

_where P.gender.value = 'male'_

_and P.active.value is true_

_and P.maritalStatus in "Marital Status"_

_Eg. define "Former smoker observation":_

_"Most recent smoking status observation" O_

_where (O.value as CodeableConcept) ~ "Former Smoker"_

_E.g. define "Absence of Cervix":_

_(\[Procedure: "Hysterectomy with No Residual Cervix"\] NoCervixProcedure_

_where FC.ToInterval(NoCervixProcedure.performed) ends on or before end of "Measurement Period" and NoCervixProcedure.status = 'completed'_

  

  

### [**Nullological Operators**](https://cql.hl7.org/03-developersguide.html#nullological-operators)

1.  Null Test is used to test whether an expression is null 

_Eg. X is null , X is not null_ 

2. Coalesce operator is used to return the first non-null expression among two or more expressions

_Eg. Coalesce(X, Y, Z)_

  

### [**String Operators**](https://cql.hl7.org/03-developersguide.html#string-operators)

1. Length Operator is used to determine the length of string 

_Eg. Length(X)_

2. Position Operator is used to determine the position of a string and will return the index of the string

_Eg. PositionOf('cde', 'abcdefg')_

3.  Combine operator is used to combine a list of strings

_Eg. Combine({ 'ab', 'cd', 'ef' })_

4. Split Operator is used to split a list of strings

_Eg. Split('completed;refused;pending', ';') returns { 'completed', 'refused', 'pending' }_

  

  

  

  

## Gotchas

1.  Sort clauses don’t require usage of an alias. We don’t need to say E.sort by length of stay.

    _Eg. \[Encounter: "Inpatient"\] E_
    _return Tuple { id: E.identifier, lengthOfStay: duration in days of E.period }_ 
     _sort by lengthOfStay_

2.  Retrieve query default behavior is to return distinct data.
     _Eg. if the query is to retrieve all blood pressure observations and if there are two blood pressure observations on the same date, only one observation will be returned. The all operator should be used to undo the default distinct behavior._
     _Eg. If two encounters have the same value for lengthOfStay, that value will only appear once in the result unless the all keyword is used_
     _\[Encounter: "Inpatient"\] E r_
      _return all E.lengthOfStay_
3.  Equality and Equivalence 

-  Note the use of the equivalent operator (~) rather than equality (=). For codes, equivalence merely tests if the code system and code are the same, but does not check the code system version.

- String Equality is cap sensitive _Eg. ('Abel' = 'abel') is false_

- String Equivalence ignores case, locale, and whitespace. _Eg. 'Abel' = 'abel') is true_

4.  The sum operator works only on a list of quantities or numbers not a list of values like Encounters
5.  Inclusive a.k.a closed boundaries are indicated with square brackets \[ \], and exclusive a.k.a open boundaries are indicated with parentheses ( ).

## Glossary

1.  [Declarations](https://cql.hl7.org/02-authorsguide.html#declarations) and [LIbraries](https://cql.hl7.org/03-developersguide.html#libraries-1)
2.  [Types of Queries](https://cql.hl7.org/02-authorsguide.html#queries) 
3.  [Values supported in CQL](https://cql.hl7.org/02-authorsguide.html#values)
4.  [Operations supported in CQL](https://cql.hl7.org/02-authorsguide.html#operations)