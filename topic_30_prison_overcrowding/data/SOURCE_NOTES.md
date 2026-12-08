# Topic 30 data source notes

**Primary source:** National Crime Records Bureau (NCRB), *Prison Statistics India 2024* (30th edition), reporting prison position as on 31 December 2024.

Official report: https://www.ncrb.mha.gov.in/uploads/files/PSI-2024Ason15092026.pdf

The files in this folder are tabular extracts transcribed from the report: Table 1.2 (state/UT capacity, inmate population and occupancy), Table 2.1 (convict and undertrial counts), and the national summary tables for trends, undertrial detention duration and jail-type distribution. They are real reported data; no synthetic records have been added.

**Data handling:** the report uses a dash where a rate is not calculated (for example, where the relevant capacity is zero). Those entries are stored as blank/NA, not as zero. State/UT labels are retained in an uppercase form to make the two state-wise tables joinable. Percentages are copied as published, not recalculated.

**Coverage and caution:** data describe the national prison position at a single reference date. State-level relationships are descriptive and do not establish why a state has a given occupancy level. NCRB tables are administrative returns and should be interpreted with the reporting definitions in the source report.
