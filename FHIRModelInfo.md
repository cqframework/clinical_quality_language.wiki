To support the use of CQL with FHIR, the translator includes _model info_ (descriptions of the structures and types available in a model) for each version of FHIR. To use CQL with FHIR, include a `using` declaration referencing FHIR for one of the following versions:

|Version|Description|
|---|---|
|1.0.2|[FHIR DSTU2 Release](http://hl7.org/fhir/DSTU2/index.html)|
|1.6|[FHIR STU3 Ballot + Connectathon 13 (Baltimore)](http://hl7.org/fhir/2016Sep/) |
|1.8|[FHIR STU3 Candidate + Connectathon 14 (San Antonio)](http://hl7.org/fhir/2017Jan/) |
|3.0.1|[FHIR STU3 Release](http://hl7.org/fhir/STU3/) |
|3.2.0|[FHIR R4 Draft for Comment](http://hl7.org/fhir/2018Jan) |
|4.0.1|[FHIR R4](http://hl7.org/fhir/2018Jan) |

NOTE: Model Info for versions `3.0.0` and `4.0.0` is still available for backwards compatibility, but new artifacts should use `3.0.1` and `4.0.1`

## Retrievable Types (R4)

|Type|Primary Code Path|
|---|---|
|[Account](http://hl7.org/fhir/Account.html)|type|
|[ActivityDefinition](http://hl7.org/fhir/ActivityDefinition.html)|topic|
|[AdverseEvent](http://hl7.org/fhir/AdverseEvent.html)|event|
|[AllergyIntolerance](http://hl7.org/fhir/AllergyIntolerance.html)|code|
|[Appointment](http://hl7.org/fhir/Appointment.html)|serviceType|
|[Basic](http://hl7.org/fhir/Basic.html)|code|
|[BodyStructure](http://hl7.org/fhir/BodyStructure.html)|location|
|[CarePlan](http://hl7.org/fhir/CarePlan.html)|category|
|[CareTeam](http://hl7.org/fhir/CareTeam.html)|category|
|[ChargeItemDefinition](http://hl7.org/fhir/ChargeItemDefinition.html)|code|
|[Claim](http://hl7.org/fhir/Claim.html)|type|
|[ClinicalImpression](http://hl7.org/fhir/ClinicalImpression.html)|code|
|[Communication](http://hl7.org/fhir/Communication.html)|category|
|[CommunicationRequest](http://hl7.org/fhir/CommunicationRequest.html)|category|
|[Composition](http://hl7.org/fhir/Composition.html)|type|
|[Condition](http://hl7.org/fhir/Condition.html)|code|
|[Consent](http://hl7.org/fhir/Consent.html)|category|
|[Coverage](http://hl7.org/fhir/Coverage.html)|type|
|[DetectedIssue](http://hl7.org/fhir/DetectedIssue.html)|code|
|[Device](http://hl7.org/fhir/Device.html)|type|
|[DeviceMetric](http://hl7.org/fhir/DeviceMetric.html)|type|
|[DeviceRequest](http://hl7.org/fhir/DeviceRequest.html)|code|
|[DeviceUseStatement](http://hl7.org/fhir/DeviceUseStatement.html)|device.code|
|[DiagnosticReport](http://hl7.org/fhir/DiagnosticReport.html)|code|
|[Encounter](http://hl7.org/fhir/Encounter.html)|type|
|[EpisodeOfCare](http://hl7.org/fhir/EpisodeOfCare.html)|type|
|[ExplanationOfBenefit](http://hl7.org/fhir/ExplanationOfBenefit.html)|type|
|[Flag](http://hl7.org/fhir/Flag.html)|code|
|[Goal](http://hl7.org/fhir/Goal.html)|category|
|[GuidanceResponse](http://hl7.org/fhir/GuidanceResponse.html)|module|
|[HealthcareService](http://hl7.org/fhir/HealthcareService.html)|type|
|[Immunization](http://hl7.org/fhir/Immunization.html)|vaccineCode|
|[Library](http://hl7.org/fhir/Library.html)|topic|
|[Location](http://hl7.org/fhir/Location.html)|type|
|[Measure](http://hl7.org/fhir/Measure.html)|topic|
|[MeasureReport](http://hl7.org/fhir/MeasureReport.html)|measure.topic|
|[Medication](http://hl7.org/fhir/Medication.html)|code|
|[MedicationAdministration](http://hl7.org/fhir/MedicationAdministration.html)|medication|
|[MedicationDispense](http://hl7.org/fhir/MedicationDispense.html)|medication|
|[MedicationRequest](http://hl7.org/fhir/MedicationRequest.html)|medication|
|[MedicationStatement](http://hl7.org/fhir/MedicationStatement.html)|medication|
|[MessageDefinition](http://hl7.org/fhir/MessageDefinition.html)|event|
|[Observation](http://hl7.org/fhir/Observation.html)|code|
|[OperationOutcome](http://hl7.org/fhir/OperationOutcome.html)|issue.code|
|[Patient](http://hl7.org/fhir/Patient.html)|N/A|
|[PractitionerRole](http://hl7.org/fhir/PractitionerRole.html)|code|
|[Procedure](http://hl7.org/fhir/Procedure.html)|code|
|[ProcedureRequest](http://hl7.org/fhir/ProcedureRequest.html)|code|
|[Questionnaire](http://hl7.org/fhir/Questionnaire.html)|name|
|[ReferralRequest](http://hl7.org/fhir/ReferralRequest.html)|type|
|[RelatedPerson](http://hl7.org/fhir/RelatedPerson.html)|relationship|
|[RiskAssessment](http://hl7.org/fhir/RiskAssessment.html)|code|
|[SearchParameter](http://hl7.org/fhir/SearchParameter.html)|target|
|[Sequence](http://hl7.org/fhir/Sequence.html)|type|
|[Specimen](http://hl7.org/fhir/Specimen.html)|type|
|[Substance](http://hl7.org/fhir/Substance.html)|code|
|[SupplyDelivery](http://hl7.org/fhir/SupplyDelivery.html)|type|
|[SupplyRequest](http://hl7.org/fhir/SupplyRequest.html)|category|
|[Task](http://hl7.org/fhir/Task.html)|code|
