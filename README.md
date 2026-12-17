# Drug Burden Index (DBI) Calculator
# This is the workflow and the python code that prepare medication data and calculates DBI for patients (in our case Alzheimer Disease)

**1. Prepared medication records**
Patient, medication, ATC code, daily dose, minimum effective dose, eligibility

**2. Medication eligibility**
Identify medications contributing to DBI

**3. calculate medication-level DBI**
\(\displaystyle DBI_i=\frac{D_i}{D_i+\delta_i}\)

**4. Calculate patient-level DBI**
\(\displaystyle DBI_{\mathrm{patient}}=\sum_i DBI_i\)

**5. DBI outcomes**
Maximum, mean, minimum DBI; exposure categories; patient-level summaries and quality-control reports
