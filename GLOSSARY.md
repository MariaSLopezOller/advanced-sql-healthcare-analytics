# Clinic glossary

The words this project uses, and the ones it avoids. The marts, metrics and tests use these terms
and no others, so a number always means the same thing. The clinic is fictional and all data is synthetic.

## People

**Patient**:
A real person known to the clinic. One row in `raw_patients`, one `patient_id`.
_Avoid_: Client, member, customer

**Intake form**:
One registration form as it was submitted. The same person can submit several, with different spellings, so forms are not people.
_Avoid_: Patient, registration, record

**Golden record**:
The single row that represents a real person after the duplicated intake forms are matched and merged (`dim_patient_intake_golden`).
_Avoid_: Master record, deduplicated patient

**Physician**:
A clinician assigned to one leaf department.
_Avoid_: Doctor, provider

## Organisation

**Department**:
A unit of the hospital where encounters happen. Departments sit in a hierarchy: Hospital, Division, Department.
_Avoid_: Ward, unit, service

**Hospital total**:
The roll-up of every department. It must equal the sum of the leaf departments (a test checks it).
_Avoid_: Grand total

## Care

**Encounter**:
One contact between a patient and the clinic: `outpatient`, `emergency` or `inpatient`.
_Avoid_: Visit, appointment, episode

**Inpatient stay**:
An encounter of type `inpatient`, from admission to discharge, with a valid date range. Stays whose discharge date is before admission are flagged, not hidden.
_Avoid_: Admission, hospitalisation

**Length of stay**:
Days between admission and discharge of an inpatient stay.
_Avoid_: Duration, LOS (outside code)

**Readmission**:
An inpatient admission of the same patient within 30 days of a discharge. The window is the variable `readmission_window_days`.
_Avoid_: Return, bounce-back

**Eligible index stay**:
A discharge whose full 30-day follow-up window fits inside the observation period. Only these count in the readmission rate, otherwise late discharges would look better than they are.
_Avoid_: Valid discharge, denominator stay

**Frequent emergency user**:
A patient with three or more emergency encounters inside any rolling 90-day window.
_Avoid_: Frequent flyer, high utiliser

**Observation period**:
The calendar year the analyses look at (`observation_start` to `observation_end`). Data outside it is not reported.
_Avoid_: Reporting year, date range

## Treatment

**Fill**:
One pharmacy dispensing of a chronic drug, with a start date and days of supply.
_Avoid_: Prescription (a prescription can have several fills), refill

**Coverage period**:
The days a patient holds medicine, built by merging overlapping fills of the same drug.
_Avoid_: Treatment window, course

**Proportion of days covered (PDC)**:
Covered days divided by days in the treatment span, per patient and drug.
_Avoid_: Compliance rate, adherence score

**Adherent**:
A patient-drug treatment with a PDC at or above 0.8 (`pdc_adherence_threshold`).
_Avoid_: Compliant

**Treatment gap**:
A run of days inside a treatment span with no medicine on hand.
_Avoid_: Lapse, drop-out

**HbA1c target**:
A result below 7%, used to judge whether diabetic patients are in control.
_Avoid_: Sugar level

## Analysis

**Cohort**:
Patients grouped by the month of their first encounter.
_Avoid_: Segment, group

**Retention**:
The share of a cohort with another encounter in each of the following months.
_Avoid_: Loyalty, return rate

**Lift**:
How much more often two conditions appear together than chance predicts. Above 1 means they co-occur more than independence would give.
_Avoid_: Correlation

## Data quality

**Defect**:
A deliberately planted problem in the synthetic data: an orphan physician, impossible dates or lab values, duplicated forms. Staging flags it, marts decide what to exclude.
_Avoid_: Error, dirty row

**Quality rule**:
One check in the scorecard, with failed rows, a tolerance and a status of PASS, WARN or FAIL.
_Avoid_: Test (tests are dbt tests; rules are scorecard rows)

**Data classification**:
The sensitivity label of a model or seed: `internal`, `personal` or `special_category` (health data, UK GDPR Article 9).
_Avoid_: Sensitivity level, tag
