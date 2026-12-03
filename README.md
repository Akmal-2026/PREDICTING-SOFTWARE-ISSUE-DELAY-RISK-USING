# AKMAL JAVED DISSERTATION

## Project files

This repository contains the Jupyter Notebook and the historical Jira issue-delay dataset used for the dissertation study.

## Software requirements

- Python 3.10 or later
- Jupyter Notebook or JupyterLab
- pandas
- NumPy
- scikit-learn
- matplotlib
- seaborn
- joblib

The notebook checks for missing Python libraries in Step 02 and attempts to install them using `pip`. An internet connection and permission to install packages may be required.

To install the libraries manually, open a terminal in the project folder and run:

```bash
python -m pip install pandas numpy scikit-learn matplotlib seaborn joblib notebook
```

If you use JupyterLab, install it with:

```bash
python -m pip install jupyterlab
```

## Folder structure

Keep the notebook and the `04_Working_Data` folder at the same project level.

```text
AKMAL JAVED DISSERTATION/
├── README.md
├── AKMAL JAVED DISSERTATION.ipynb
├── 01_Original_Download/
│   └── EMSE2017.zip
├── 03_Results/
└── 04_Working_Data/
    ├── creation/
    │   ├── apache_creation.csv
    │   ├── duraspace_creation.csv
    │   ├── javanet_creation.csv
    │   ├── jboss_creation.csv
    │   ├── jira_creation.csv
    │   ├── moodle_creation.csv
    │   ├── mulesoft_creation.csv
    │   └── wso2_creation.csv
    ├── due/
    │   ├── apache_due.csv
    │   ├── duraspace_due.csv
    │   ├── javanet_due.csv
    │   ├── jboss_due.csv
    │   ├── jira_due.csv
    │   ├── moodle_due.csv
    │   ├── mulesoft_due.csv
    │   └── wso2_due.csv
    └── discussion/
        ├── apache_discussion.csv
        ├── duraspace_discussion.csv
        ├── javanet_discussion.csv
        ├── jboss_discussion.csv
        ├── jira_discussion.csv
        ├── moodle_discussion.csv
        ├── mulesoft_discussion.csv
        └── wso2_discussion.csv
```

The notebook requires all 24 CSV files. Do not rename them or change the folder names. The `01_Original_Download/EMSE2017.zip` file is retained as the original dataset archive.

## How to run the notebook

1. Download or clone the complete repository.
2. Extract the ZIP archive if you downloaded the project as a ZIP.
3. Confirm that `AKMAL JAVED DISSERTATION.ipynb` is in the project root and that the `04_Working_Data` folder is beside it.
4. Open a terminal or command prompt in the project root.
5. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

   Or start JupyterLab:

   ```bash
   jupyter lab
   ```

6. Open `AKMAL JAVED DISSERTATION.ipynb`.
7. Run the notebook from the first cell to the last using **Run All**.

The notebook locates the dataset by searching the current folder and its parent folders for `04_Working_Data`. Running from the project root is recommended.

## Notebook outputs

The notebook displays data inventories, integrity checks, target summaries, split summaries, model evaluation metrics, confusion matrices and feature-importance outputs.

Generated CSV result files are saved in the `03_Results` folder. If the folder does not exist, the notebook creates it.

## Reproducibility notes

- The notebook uses fixed random seeds for the classifiers.
- The three prediction stages are evaluated separately.
- The target is defined from `delaydays`: values greater than zero are delayed; zero is not delayed.
- The target column and issue identifiers are excluded from the predictors.
- The original CSV files are read as input and are not overwritten by the notebook.

## Dataset source and acknowledgement

The project data are provided in the included `EMSE2017` folder. This contains the dataset README and the associated research paper/preprint. Please retain these source materials and follow the dataset's original citation and licence conditions when using or redistributing the data.

The repository used for the dataset collection is:

https://github.com/jai2shukla/JIRA-Estimation-Prediction
