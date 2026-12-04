# credit-card-default-prediction

Predicting credit card default of clients in Taiwan using the UCI "Default of Credit Card Clients" dataset.

## Dataset

The project uses the [Default of Credit Card Clients](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients) dataset from the UCI Machine Learning Repository (30,000 clients, 23 features and a binary target).

The raw data is not tracked in this repository. It is downloaded automatically (see Setup below).

See [docs/dataset.md](docs/dataset.md) for the variable descriptions, value codes and findings about the data.

## Setup

Requirements: macOS or Linux, Python 3.12 and GNU Make. On Windows, see [Windows](#windows).

Clone the repository and run, from the project root:

```bash
git clone git@github.com:m-mahdi-jafari-yazani/credit-card-default-prediction.git
cd credit-card-default-prediction
make all
```

This single command:

1. creates the virtual environment `.venv` (if it does not exist),
2. installs the pinned packages from `requirements.txt` (if they are not installed or `requirements.txt` changed),
3. downloads the dataset into `data/raw/` and verifies its SHA-256 checksum (an existing valid file is not downloaded again).

It is safe to run repeatedly: steps that are already done are skipped.

Other targets:

| Command      | Description                                              |
| ------------ | -------------------------------------------------------- |
| `make help`  | List the available targets                               |
| `make setup` | Create the virtual environment and install packages only |
| `make data`  | Download the dataset only                                |

If Python 3.12 is installed under another name, pass it explicitly, for example `make all PYTHON=/path/to/python3.12`.

### Windows

The setup commands need a Linux environment. On Windows, use WSL (Windows Subsystem for Linux):

1. Open PowerShell as administrator, run `wsl --install`, and restart the computer.
2. Open the Ubuntu app and install the requirements:

   ```bash
   sudo apt update
   sudo apt install -y git make python3.12 python3.12-venv
   ```

   Check with `python3.12 --version`. If it is not found, install Python 3.12 from another source before continuing.

3. Clone the repository inside the WSL home directory (for example `~/projects`), not under `/mnt/c`, and follow the steps above.
4. To work in VS Code, install the "WSL" extension and run `code .` from the project folder inside WSL.

## Usage

Activate the environment and open the notebooks:

```bash
source .venv/bin/activate
jupyter notebook
```

In VS Code, select `.venv/bin/python` as the notebook kernel.

Run each notebook from the `notebooks/` folder (the default in Jupyter and VS Code), because the notebooks use relative paths such as `../data/raw/`.

Run the notebooks in numbered order, because later notebooks read the output of earlier ones: for example, notebook 02 creates `data/interim/cleaned.csv` and notebook 03 reads it to create the train and test sets in `data/processed/`.

## Project structure

```
.
├── .github/workflows/   # Automated checks for pull requests
├── data/raw/            # Raw dataset (downloaded by `make data`, not tracked)
├── data/interim/        # Intermediate data created by notebooks (not tracked)
├── data/processed/      # Final train/test sets created by notebooks (not tracked)
├── docs/                # Project documentation
├── notebooks/           # Jupyter notebooks, numbered in execution order
├── src/                 # Python code (dataset download script)
├── CONTRIBUTING.md      # Commit message format and collaboration workflow
├── LICENSE
├── Makefile             # Environment and data setup
├── README.md
└── requirements.txt     # Pinned Python dependencies
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the commit message format and the collaboration workflow.

## Authors

- Mohammadmahdi Jafari Yazani
- Helia Sadeghi

## License

The code in this repository is released under the [MIT License](LICENSE).

The dataset is provided by the UCI Machine Learning Repository under the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) license and is not included in this repository.

## Status

Work in progress.
