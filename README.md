# SpaceX Falcon 9 Data Wrangling

A Jupyter Notebook project preparing historical Falcon 9 launch records for analysis and classification.

This exercise is part of the IBM Data Science Professional Certificate capstone learning pathway.

## Project Goal

Explore launch-site, orbit, and landing-outcome information, then derive a binary label indicating whether a first-stage landing was successful.

## Workflow

1. Load and inspect launch records.
2. Count launches by launch site.
3. Examine orbit frequencies.
4. Review booster landing outcomes.
5. Convert outcome categories into a binary target (`Class`).
6. Summarise the resulting target distribution.

## Target Definition

- `Class = 1`: successful landing
- `Class = 0`: unsuccessful landing

The exact mapping of original outcome categories is defined in the notebook and should be reviewed before reusing the dataset.

## Tools

- Python
- Pandas
- NumPy
- Jupyter Notebook

## Repository Contents

```text
.
├── SpaceX Falcon 9 Data Wrangling.ipynb
└── README.md
```

## Running the Notebook

Install the libraries imported in the notebook and launch Jupyter:

```bash
jupyter notebook
```

Open `SpaceX Falcon 9 Data Wrangling.ipynb` and run its cells in order.

## Interpretation

The previous README reported an approximate 66% landing success rate. Treat this as a notebook-specific result, not a universal Falcon 9 landing rate. The exact sample and calculation should be checked before citing it elsewhere.

## Next Steps

Document the input data, provide reproducible dependencies, and connect the cleaned data to downstream analysis.

## Author

Jehosaphat Brobbey Impiani  
[GitHub](https://github.com/Slimjoey56)