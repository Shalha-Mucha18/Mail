# Text Classification

This project uses Data Version Control (DVC) to manage data, models, and the machine learning pipeline.

## Data Version Control (DVC) Documentation

### 1. Overview
DVC is a tool for data science that takes advantage of the existing software engineering toolset. It helps machine learning teams manage large datasets, make projects reproducible, and collaborate effectively. Think of it as "Git for data".

### 2. Setup
To set up the project environment with DVC:

1.  **Install Requirements**: Ensure `dvc` and `dvc-s3` are installed.
    ```bash
    pip install dvc dvc-s3
    ```

2.  **Pull Data**: If you have cloned the repo, pull the data from the remote storage.
    ```bash
    dvc pull
    ```

### 3. Basic Workflow

-   **Initialize DVC**: (Already done for this project)
    ```bash
    dvc init
    ```

-   **Track Files**: To track a data file or model:
    ```bash
    dvc add data/raw/data.csv
    ```
    This creates a `.dvc` file (e.g., `data/raw/data.csv.dvc`) which should be committed to Git.

-   **Reproduce Pipeline**: Run the pipeline defined in `dvc.yaml`.
    ```bash
    dvc repro
    ```
    This command checks dependencies and outputs, running only the stages that have changed.

-   **Push/Pull Data**: Sync data with the remote storage.
    ```bash
    dvc push  # Upload data to remote
    dvc pull  # Download data from remote
    ```

### 4. Project Specifics

-   **Remote Storage**: This project uses an S3 bucket as the default remote storage (`dvcstore`).
    Configuration is in `.dvc/config`.
    ```bash
    dvc remote default dvcstore
    ```

-   **Pipeline (`dvc.yaml`)**:
    The project pipeline consists of the following stages:
    1.  `data_ingestion`: Ingests raw data.
    2.  `data_preprocessing`: Cleans and pre-processes the data.
    3.  `feature_engineering`: Transforms data into features.
    4.  `model_building`: Trains the model.
    5.  `model_evaluation`: Evaluates the model and generates metrics.

    To run the full pipeline:
    ```bash
    dvc repro
    ```

-   **Metrics**:
    Metrics are tracked in `reports/metrics.json`. View them with:
    ```bash
    dvc metrics show
    ```
