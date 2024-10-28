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

```
<ns4:modelInfo name="System" version="1.0.0" url="urn:hl7-org:elm-types:r1" targetQualifier="system"
               xmlns:ns4="urn:hl7-org:elm-modelinfo:r1" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
```

This URL is the canonical identifier for the model.  Currently, the model's URL is encoded in named type specifiers in generated ELM, e.g.:

```
{ resultType: { 
```

To remain backward compatible with existing ELM tooling, libraries that are taking the place of models in the tooling need to be able to express their canonical URL so that this information can be added to type specifiers.

The proposed syntax is:

```
library System : 'urn:hl7-org:elm-types:r1' version '1.0.0'
```

This syntax is similar to value set declarations with versions, e.g.:
```
valueset "Advanced Illness": 'https://www.ncqa.org/fhir/valueset/2.16.840.1.113883.3.464.1004.1465' version '2024.0.0'
```

The new grammar becomes:
```
libraryDefinition
    : 'library' qualifiedIdentifier ('version' versionSpecifier)?
    ;
```

The ELM `VersionedIdentifier` node that captures this information currently would look like this:
```
<identifier id="{urn:hl7-org:elm-types:r1}System" version="1.0.0"/>
```
Alternatively, it could be:
```
<identifier id="System" system="urn:hl7-org:elm-types:r1" version="1.0.0"/>
```
Or, the schema could be updated to add a `url` property to capture the library's canonical URL.  This would require updating the ELM schema to a new version.


