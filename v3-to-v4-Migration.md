This page outlines the changes to this repository that are included with the v4 release.

The [#1462](https://github.com/cqframework/clinical_quality_language/pull/1462) pull request converted the `cql-to-elm` Java project and its dependencies to Kotlin Multiplatform (KMP). The new KMP project targets the JVM and JavaScript. In Java, the translator can be used practically in the same way as before (see the summary of changes below), while the new JS target makes it possible to convert CQL to ELM in the browser and Node.js.


## Summary of changes for Java users

The Java API surface of the translator remains largely the same, however some minor changes have been made to accommodate KMP conventions:

* **Dependency management**
  * Previously, you needed to add `elm-(jackson|jaxb)` and `model-(jackson|jaxb)` as extra dependencies to your project. These peer dependencies enabled the translator to load serialized ELM libraries and model info files at runtime, or write ELM output as XML or JSON. These are no longer required because the default multiplatform serialization functionality is now included with `cql-to-elm`. The `elm-(jackson|jaxb)` and `model-(jackson|jaxb)` projects have been removed.
  * For [`ucum-java`](https://github.com/FHIR/Ucum-java)-based unit validation to work in the translator on the JVM, you now need to add `ucum` as a dependency (a new project in this repository).
* **Class and interface relocation, removals, and other API changes**

| Affected class or interface                            | Changes                                                                                                                                                                                    |
|--------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `org.cqframework.cql.cql2elm.CqlTranslator`            | A new constructor overload additionally accepts an instance of `org.cqframework.cql.elm.serializing.ElmLibraryWriterProvider`, allowing you to inject a custom ELM serializer implementation   |
| `org.cqframework.cql.cql2elm.LibraryManager`           | A new constructor overload additionally accepts an instance of `org.cqframework.cql.elm.serializing.ElmLibraryReaderProvider`, allowing you to inject a custom ELM deserializer implementation |
| `org.cqframework.cql.elm.serializing.ElmLibraryWriter` | The new `write()` method accepts `kotlinx.io.Sink` instead of `java.io.Writer`.                                                                                                            |
| `org.cqframework.cql.elm.serializing.ElmLibraryReader` | The new `read()` overloads accept `String` or `kotlinx.io.Source`                                                                                                                          |
| `org.cqframework.cql.elm.tracking.Trackable` and `org.cqframework.cql.elm.tracking.TrackBack`                                                                                                                                     | Moved to `org.cqframework.cql.cql2elm.tracking.Trackable` and `org.cqframework.cql.cql2elm.tracking.TrackBack`                                                                                              |
| `org.hl7.elm_modelinfo.r1.serializing.ModelInfoReader`, `org.hl7.elm_modelinfo.r1.serializing.ModelInfoReaderFactory`, `org.hl7.elm_modelinfo.r1.serializing.ModelInfoReaderProvider` | All replaced with a single multiplatform `org.hl7.elm_modelinfo.r1.serializing.parseModelInfoXml()` method |


## `cql-to-elm`'s new KMP project structure

One of the motivations for converting to KMP was to make the JavaScript version of the CQL compiler. The new JS variant is now built alongside the JVM version as part of the same `cql-to-elm` KMP project.

The JVM and JS variants use the same core CQL to ELM translator logic under `commonMain`. These include classes like `Cql2ElmVisitor` and `LibraryBuilder` which are platform-agnostic.

Some of the original Java classes and interfaces like `CqlTranslator` and `LibrarySourceProvider` used Java I/O in their public APIs. To make the migration to v4 smoother for existing Java users, this entire functionality remains unchanged in the JVM target (under `jvmMain`), so methods like `CqlTranslator.fromFile()` continue to work as before. Where possible, the remaining, Java I/O-independent parts of these files were extracted into reusable `commonMain` classes like `BaseCqlTranslator`. In this case, the JVM-only `CqlTranslator` class extends `BaseCqlTranslator` and adds back the Java I/O-dependent methods.


## Kotlin code generation and multiplatform serialization

The previous version of the project used JAXB's xjc tool to generate Java classes from the ELM and ModelInfo XML schemas. The generated code was specific to the JVM and included JAXB annotations and methods for serialization and deserialization. At runtime, the translator used either JAXB or Jackson to read and write ELM and ModelInfo XML and JSON, depending on which of the `elm-(jackson|jaxb)` and `model-(jackson|jaxb)` dependencies were included in the project. The translator relied on `ServiceLoader` to discover the implementations of the `ElmLibraryReaderProvider`, `ElmLibraryWriterProvider`, and `ModelInfoReaderProvider` interfaces to use for this purpose.

In v4, a custom plugin is used to generate pure-Kotlin ELM and model info classes (from the same XML schemas) which do not depend on JAXB but otherwise have the same structure as the previous Java classes. Runtime parsing and writing of XML is now handled by the custom multiplatform XML methods, while `kotlinx.serialization` is used for JSON. This functionality is available in the translator by default, so no peer dependencies are required.

In case you need to customize the serialization behavior for ELM, you can use the new constructor overloads of `CqlTranslator` and `LibraryManager` to provide your own `ElmLibraryReaderProvider` and `ElmLibraryWriterProvider` implementations.


## `ModelInfoProvider` and `LibrarySourceProvider` discovery (JVM only)

`ServiceLoader`-based discovery of `ModelInfoProvider` and `LibrarySourceProvider` implementations works on the JVM the same way as before.


## The new CQL compiler for JavaScript environments

The JS variant of the compiler is currently in beta, and its API may change in a backwards-incompatible way before reaching a stable release. The goal is to provide an API that is similar to the Java API, while accommodating the differences between the two platforms.

Here is a simple example of how the JS compiler can be used currently:

```js
import { LibraryManager, CqlTranslator } from "cql-all-cql-to-elm";

const getModelXml = (id, system, version) => {
  // Your implementation of model info provider returning a string with
  // the XML content of the requested model info, or null if not found.
}

const getLibraryCql = (id, system, version) => {
  // Your implementation of library source provider returning a string
  // with the CQL source of the included library.
}

const validateUnit = (unit) => {
  // Your implementation of unit validation returning null if the unit
  // is valid, or a string with an error message if not.
}

const libraryManager = new LibraryManager(
  getModelXml,
  getLibraryCql,
  validateUnit
)

const cqlTranslator = new CqlTranslator(
  cqlText, // CQL source as a string
  libraryManager
)

const elmJson = cqlTranslator.toJson()
```

A more complete example, including how to set up a web app that uses the JS compiler, can be found in `Src/js/cql-to-elm-ui`.
