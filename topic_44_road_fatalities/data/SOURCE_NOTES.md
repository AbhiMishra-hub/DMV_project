# Topic 44 data source notes

**Dataset:** *Road Accident Data 2020 India* (Kaggle). A Kaggle analysis page identifies this dataset as its input: https://www.kaggle.com/code/debalinamitra/road-accidents-in-india-regulatory-affairs

**CSV source copy used to transcribe the excerpt:** https://raw.githubusercontent.com/DeepakChandola35/Road-Accident-India-2020-Analysis/main/Regulatory%20Affairs%20of%20Road%20Accident%20Data%202020%20India.csv

The Kaggle source contains 9,550 rows covering 50 million-plus cities. The supplied CSV is a **curated real-data excerpt**, not the entire Kaggle file. It contains 32 source rows: pedestrian and bicycle counts for 16 cities, filtered to `Cause category = Impacting Vehicle/Object` and `Outcome of Incident = Persons Killed`. The original count values and city spellings are retained. No synthetic rows or random values are included.

**Important limitation:** the source is aggregated city-level data for 2020. It is not a crash-by-crash dataset and does not contain exposure denominators, road geometry, speed, lighting, traffic volume, enforcement activity, ambulance response time or injury severity at individual-crash level. Therefore this analysis compares reported counts only; it cannot estimate per-capita/per-trip risk or prove that a particular infrastructure or policing measure caused a change. Download the full Kaggle CSV to extend the same filters to all included city/category rows.
