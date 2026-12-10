# Introduction to Data Analysis with Pandas and NumPy

**Udacity Nanodegree** · [Data Analyst](https://www.udacity.com/course/data-analyst-nanodegree--nd002)

**Course 2 (C2)** · [Introduction to Data Analysis with Pandas and NumPy](https://www.udacity.com/course/intro-to-data-analysis--cd12529)

These Jupyter notebooks cover the data analysis process, from asking a question and inspecting raw data to cleaning it, exploring patterns, and communicating findings. This coursework is part of Robert Ishimura Sousa's MSc in Artificial Intelligence (MSAI), for which the Data Analyst Nanodegree is required.

## Repository guide

| Section | What you'll practice |
| --- | --- |
| [Exploring and Inspecting Data](Exploring-Inspecting-Data/) | Load CSV files with pandas, inspect data types and missing values, and formulate questions. |
| [Manipulating Data with Pandas and NumPy](Manipulating-Data-Pandas-Numpy/) | Filter rows, fix data types, handle missing values, and combine datasets. |
| [Communicating Results](Communicating-Results/) | Summarize distributions, compare groups, and build plots to communicate findings. |
| [Investigate a Dataset](Project-Investigate-Dataset/) | Apply the workflow to a dataset of your choice from the included options. |

## Course project

[Investigate a Dataset](Project-Investigate-Dataset/Investigate_a_Dataset.ipynb) is Udacity's starter notebook. It includes sections for the research questions, data wrangling, exploratory analysis, and conclusions. The project is at the starter stage, with no dataset selected or findings reported.

| Dataset option | Included files |
| --- | --- |
| FBI NICS firearm background checks and U.S. Census data | [Background checks and census CSVs](Project-Investigate-Dataset/Database_Ncis_and_Census_data/) |
| TMDb movies | [Movie CSV](Project-Investigate-Dataset/Database_TMDb_movie_data/) |
| Medical appointment no-shows | [Appointment CSV](Project-Investigate-Dataset/Database_No_show_appointments/) |

## Run locally

Install Git and Python 3.12. From a terminal on macOS or Linux, run:

```bash
git clone https://github.com/robertishimurasousa/Udacity-Introduction-Data-Analysis-Pandas-NumPy.git
cd Udacity-Introduction-Data-Analysis-Pandas-NumPy
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab pandas numpy matplotlib
python -m jupyterlab
```

Start with [Questions for Analysis](Exploring-Inspecting-Data/questions/questions.ipynb), which reads a CSV and inspects the available columns. Open notebooks from their own folders so relative paths to the CSVs resolve. Some exercises contain blanks to complete before all cells will run. Where available, a separate solution notebook provides a worked example.

See the [license and attribution notice](LICENSE.md) for reuse terms and the [security policy](SECURITY.md) for private vulnerability reporting.
