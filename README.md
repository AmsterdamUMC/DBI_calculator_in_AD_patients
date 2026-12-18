# Drug Burden Index (DBI) Calculator
# This is the workflow and the python code that prepare medication data and calculate DBI for patients (in our case Alzheimer's Disease)

Purpose
-------
Calculate medication-level and patient-level Drug Burden Index
(DBI) from prepared medication records.

The calculator is designed for general research use and is not
specific to any healthcare organisation or patient population.

Expected input
--------------
One row per medication record, with at least:

- patient_id
- medication_id
- daily_dose
- minimum_effective_dose
- eligible_for_dbi

Optional fields:
- start_date
- end_date

DBI formula
-----------
Medication-level:

    DBI = daily_dose / (daily_dose + minimum_effective_dose)

Patient-level:

    Patient DBI = sum of concurrent medication-level DBI values

Important
---------
Medication eligibility and the minimum effective dose must be
defined using an appropriate, documented reference source.

This module does not independently determine which medications
are eligible for DBI.

------------------------
Summary of the workflow:
------------------------
**1. Prepared medication records:**
  Patient, medication, ATC code, daily dose, minimum effective dose, eligibility

**2. Medication eligibility:**
  Identify medications contributing to DBI

**3. Calculate medication-level DBI:**
   $DBI_i=\frac{D_i}{D_i+\delta_i}$

**4. Calculate patient-level DBI:**
  $DBI_{\mathrm{patient}}=\sum_i DBI_i$
----------------------------------------
**5. DBI outcomes:**
  Maximum, mean, minimum DBI; exposure categories; patient-level summaries and quality-control reports
-------------------
Author: H. Pirnejad
-------------------
