# traffic-accident-severity-predictor
Course project for the CMPT455 - Data Mining class at SFU.

## Dataset
[US Accidents (2016 - 2023) -- 500k Sampled Version](https://drive.google.com/file/d/1U3u8QYzLjnEaSurtZfSAS_oh9AT2Mn8X)

## Running on Google Colab

Open any notebook below, then click **Runtime** --> **Run all**. Each notebook runs on its own, downloading the dataset and running preprocessing first if needed.

- [preprocessing.ipynb](https://colab.research.google.com/github/ZSchuler/traffic-accident-severity-predictor/blob/main/preprocessing.ipynb)
- [clustering.ipynb](https://colab.research.google.com/github/ZSchuler/traffic-accident-severity-predictor/blob/main/clustering.ipynb)
- [classifier.ipynb](https://colab.research.google.com/github/ZSchuler/traffic-accident-severity-predictor/blob/main/classifier.ipynb)

## Running Locally

Create the venv (first time only):

```bash
python3 -m venv .venv
```

Activate it (each new shell):

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Download the [dataset](#dataset) and place `US_Accidents_March23_sampled_500k.csv` in the project root.

Run the notebooks in this order:

1. `preprocessing.ipynb`: cleans the data and writes `train.csv`, `val.csv`, and `test.csv` to `output/`.
2. `classifier.ipynb` or `clustering.ipynb`: both read from `output/`, so you can run either one, in any order.

**NOTE:** in VS Code, install the Python and Jupyter extensions, then use **Select Kernel** (top right of the notebook) --> **Python Environments** --> `.venv`.