# Social Activities and Adolescent Drinking: Substance Use Moderation and Group Differences

**MSDA7005 — Programming for Social Science | Group 11**

This project uses Python to examine the association between social activities and adolescent drinking, the moderating roles of smoking and marijuana use, and differences across gender and parental education groups.

## Repository structure

| File | Purpose |
| --- | --- |
| `01_7005 Data Cleaning.ipynb` | Load, clean and recode the original survey data. |
| `02_7005 Q1.ipynb` | Examine the associations between evening outings, dating frequency and drinking. |
| `03_7005 Q2.ipynb` | Examine moderation by smoking history and marijuana use. |
| `04_7005-Q3-1.ipynb` | Examine differences in the main associations across gender and parental education groups. |
| `05_7005 Q3-2.ipynb` | Examine three-way interactions and visualize subgroup differences. |
| `README.md` | Project documentation and instructions. |
| `requirements.txt` | Python package dependencies. |

## Data

This project uses the 2024 Monitoring the Future (MTF) 12th-grade survey distributed through ICPSR (study 39444). Obtain the original file `39444-0001-Data.tsv` from [ICPSR](https://www.icpsr.umich.edu/) and place it in the same directory as the notebooks. Access and use of the data are subject to ICPSR's terms.

The data-cleaning notebook generates `MTF2024_cleaned.csv`. It retains the required survey variables and weights, recodes missing and out-of-range values, and creates derived variables, including the parental education don't-know indicators. Each analysis notebook applies its own sample selection and recoding.

## Installation

Install Python 3, download or clone this repository, and open a terminal in the repository directory. Install the required packages:

```bash
python -m pip install -r requirements.txt
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

## How to run

1. Place `39444-0001-Data.tsv` in the repository directory.
2. Open `01_7005 Data Cleaning.ipynb` and run all cells to generate `MTF2024_cleaned.csv`.
3. Open `02_7005 Q1.ipynb` and run all cells.
4. Open `03_7005 Q2.ipynb` and run all cells. If the data-loading cell still contains a machine-specific path, replace it with `df = pd.read_csv("MTF2024_cleaned.csv")` before running.
5. Open `04_7005-Q3-1.ipynb` and `05_7005 Q3-2.ipynb` and run all cells in each notebook.

Run each analysis notebook in its own kernel, with the repository directory as the working directory. All four analyses use the locally generated cleaned CSV file once the Q2 path is updated. They can be run independently after data cleaning.

**Reproducibility note:** The saved Q1 outputs were produced with parental education code 7 retained as a separate category, whereas the current cleaning notebook recodes it as missing. To reproduce that earlier Q1 coding, restore code 7 using `fedu_dk` and `medu_dk` immediately after loading the cleaned CSV in Q1. Exact reproduction of the saved results should be verified with the original data.

## Outputs

The notebooks display regression estimates, statistical tests and visualizations. Q3-1 exports `q31_results.csv` and `q31_model_fit.csv` to the working directory and displays its plots directly in the notebook. Q2 also saves selected probability plots and heatmaps as PNG files.

## Group members

- Jia Zongqi
- Naifeise Abudureheman
- Li Sutong
- Song Meilin
- Zhang Xinyue

