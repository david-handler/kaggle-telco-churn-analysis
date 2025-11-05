# telecoms-churn

## Installation

To get started, create a virtual environment:

```bash
python -m venv .venv
pip install -r requirements.txt
```

I recommend using a modern python toolchain like [uv](https://docs.astral.sh/uv/). Installation of the project is then as simple as:

```bash
uv sync
```

And then you're good to go. UV will download the right version of python and set up a virtual environment for you. 

Then, navigate to the notebooks folder and open each `.ipynb` file with an appropriate viewer such as vscode's jupyter extension. The kernel to use will be the python inside the .venv folder.

## Analysis

Most of the analysis can be found in the `notebooks` folder.

Each notebook contains different parts of my initial investigation and analysis:

### 1. Exploration

Initial data analysis and cleaning procedures, including checks for invalid values and interesting 'gotcha' features of the data.

### 2. Feature Selection

Three notebooks that contain three approaches to understanding the importance of the features within the dataset using filtered, embedded and wrapper methods.

### 3. Metrics

I decide to bring in external data to supplement the analysis - more information can be found in the `Data` section below

### 4. ImBalance Gridsearch

An exploration of how best to handle the fact that the data is imbalanced. The ratio of majority to minority class numbers is 5.9:1. We ought to account for this in further analysis. I explore a few techniques such as SMOTENC.

### 5. Test Pipeline

Putting together a sensible, basic pipeline that cleans, feature engineers and then trains a model. No hypertuning or model analysis is conducted yet.

### 6. Data Analysis

Supplementing the model with basic pandas-based data analysis, such as how we can group states and areas around factors like cost (which appear to be important, according to initial analysis from 2-5).

### 7. Diagnostic Investigation

Another test pipeline, but this one with model selection/hyper tuning and model evaluation.

### 8. Final worklows

Two pipelines that go end-to-end with data cleaning and model evaluation. What separates A from B is the inclusion/absense of states as a category, as I wanted to double check that removing one wouldn't affect model analysis quality. It did not, adding weight to the data-backed feature importance ranking conclusion that cost > geography in this case.

## Data

`raw.csv` data came from [Kaggle](https://www.kaggle.com/datasets/becksddf/churn-in-telecoms-dataset/data)

`personal_disposable_income_by_state.csv` and `personal_income_by_state.csv` came from the [BEA](https://www.bea.gov/data/special-topics/distribution-of-personal-income#collapse3a)

Please see documentation available here: Distribution of Personal Income | U.S. Bureau of Economic Analysis (BEA)
*Data for 2020-2022 are based on a smaller survey sample, so results should be used with caution.
Note. (Constant 2017 dollars) denotes that the data is adjusted with BEA's Implicit Regional Price Deflators, which account for inflation and price differences across states.
Note. Ratios and Gini coefficients are based on equivalized income. Detail may not add to total due to rounding.
Last updated: July 10, 2025--prototype statistics for 2012-2023.
U.S. Bureau of Economic Analysis

