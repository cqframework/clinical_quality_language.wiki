# Well-known CQL Documentation Tags:

This list documents well-known CQL documentation tags, with the intent of standardizing these among implementations to provide consistent usage. See the [Tags](http://build.fhir.org/ig/HL7/cql/03-developersguide.html#tags) feature of CQL 1.5 for more information.

## Example

```
/*
@author: Ludwig van Beethoven
@description: Determines the cumulative duration of a list of intervals
@comment: This function collapses the input intervals prior to determining the cumulative duration
to ensure overlapping intervals do not contribute multiple times to the result
 */
define function "CumulativeDuration"(Intervals List<Interval<DateTime>>):
  Sum((collapse Intervals) X return all duration in days of X)
```

## Tag Index

### author

Describes the author of the construct.

### description

A short description of the construct.

### comment

A longer comment.

### code

A code that provides meaning for the construct.

```
/*
@code: http://snomed.info/sct|12345
*/
```



