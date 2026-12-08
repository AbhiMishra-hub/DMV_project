# Data Analytics and Visualization — Real-Data Assignments

This archive contains two assignment projects based on the uploaded IIIT Sonepat course brief:

- **Topic 30:** Undertrial Detention and Prison Overcrowding in India — official NCRB *Prison Statistics India 2024* tables.
- **Topic 44:** Reducing Road Fatalities in India with a focus on pedestrians and cyclists — a 16-city extract from the Kaggle *Road Accident Data 2020 India* dataset.

## Folder contents
Each topic folder contains source CSVs, source notes, an executed Jupyter notebook (`.ipynb`), saved figures, a metrics/output folder and a short report in DOCX and PDF format. The notebooks are the main code deliverable.

## Run the notebooks
1. Install the packages with `pip install -r requirements.txt`.
2. Open the relevant `.ipynb` file in Jupyter Notebook or JupyterLab.
3. Run all cells.

The notebooks use only the CSV files included in the archive. No synthetic data are generated.

## Data-source notes
Topic 30 source information and table coverage are documented in `topic_30_prison_overcrowding/data/SOURCE_NOTES.md`. Topic 44 source information, extraction filters and limitations are documented in `topic_44_road_fatalities/data/SOURCE_NOTES.md`. The road-safety file is a selected extract, not the complete Kaggle dataset; this is stated in the notebook and report.

## Important interpretation notes
The Topic 30 state-wise tables contain 36 State/UT observations. The Topic 44 data contain 16 cities and aggregated 2020 counts. In both notebooks, statistical tests, clustering and predictive pipelines are included as course-method demonstrations; they should not be treated as causal findings or policy-grade prediction models.

**Before submission:** fill in your name and roll number in each report, check the source links, and review the findings against the notebook outputs.
