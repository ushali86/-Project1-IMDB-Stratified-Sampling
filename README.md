# Project 1: IMDb Data Collection & Stratified Sampling

## Objective

Build a data collection pipeline using an IMDb dataset and a live OMDb API, followed by stratified sampling.

## Data Sources

- IMDb movie dataset
- OMDb Live API

## Project Workflow

1. Loaded IMDb movie data.
2. Filtered records with `titleType = movie`.
3. Extracted movie titles.
4. Connected to the OMDb live API.
5. Pulled live movie metadata from OMDb.
6. Combined IMDb and OMDb data.
7. Created strata using movie genres.
8. Applied stratified sampling.
9. Exported the final dataset as CSV.

## Stratified Sampling

The first genre from the `genres` column was used as the sampling stratum.

Missing genre values were labelled as `Unknown`.

A 50% stratified sample was created while ensuring that small strata remained represented.

## Results

- Original movie records: 26
- Stratified sample: 15
- OMDb live API records successfully collected: 3
- Final dataset columns: 31
- Final output file: `IMDB_Project1_Final.csv`

## Files

- `Project1_IMDB_Stratified_Sampling.ipynb` — Complete Jupyter Notebook
- `IMDB_Project1_Final.csv` — Final sampled dataset
- `README.md` — Project documentation

## Tools & Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Requests
- Jupyter Notebook
- OMDb API
- GitHub

## Conclusion

This project demonstrates a basic data collection workflow combining a raw IMDb dataset with live API data and applying stratified sampling to create a representative sample.
