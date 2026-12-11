
# CS587 - Robot Localization as MAP Estimation

## Project Overview

This project investigates robot localization as a Maximum A Posteriori (MAP) estimation problem using real-world robotics data.

The objective is to estimate a mobile robot's position and orientation using odometry and range-bearing measurements of known stationary landmarks.

The project compares three localization approaches:

- Extended Kalman Filter (EKF)
- Batch MAP Estimation using Nonlinear Least Squares
- Robust Batch MAP Estimation using Huber Loss

The approaches will be evaluated in terms of localization accuracy, computational efficiency, robustness to measurement outliers, and performance during periods of limited landmark visibility.

## Team Members

- Azfar Asif
- Abdullah Javaid
- Sufiyan

## Dataset

We use Dataset 1 from the UTIAS Multi-Robot Cooperative Localization and Mapping (MRCLAM) Dataset, provided by the Autonomous Space Robotics Laboratory at the University of Toronto.

Official dataset source:
https://asrl.utias.utoronto.ca/datasets/mrclam/index.html

### Dataset Characteristics

- Dataset: MRCLAM Dataset 1
- Experiment duration: Approximately 25 minutes
- Number of robots: 5
- Number of stationary landmarks: 15
- Environment: Indoor experimental workspace
- Odometry: Commanded linear and angular velocities
- Measurements: Range and bearing observations
- Ground truth: Vicon motion-capture system
- File format: Plain text (.dat)

### Dataset Files

The dataset contains 17 files:

| File | Description |
|---|---|
| Barcodes.dat | Mapping between subject IDs and barcode IDs |
| Landmark_Groundtruth.dat | Known landmark positions and their uncertainties |
| RobotX_Odometry.dat | Timestamped linear and angular velocity commands |
| RobotX_Measurement.dat | Timestamped range-bearing observations |
| RobotX_Groundtruth.dat | Actual robot positions and orientations |

Here, X represents robot IDs from 1 to 5.

The original dataset files are stored in:

`data/raw/MRCLAM_Dataset1/`

The raw files are preserved without modification to ensure reproducibility and consistency across all experiments.

### Dataset Citation

Leung, K. Y. K., Halpern, Y., Barfoot, T. D., and Liu, H. H. T. (2011).
The UTIAS Multi-Robot Cooperative Localization and Mapping Dataset.
The International Journal of Robotics Research, 30(8), 969–974.

All credit for the original dataset belongs to its authors.

## Problem Formulation

The robot state consists of three variables:

- x: Horizontal position in metres
- y: Vertical position in metres
- theta: Robot orientation in radians

The localization algorithms estimate the robot trajectory using:

- Odometry-based motion predictions
- Range-bearing landmark observations
- Known stationary landmark positions
- An initial pose prior

Ground-truth data is used for initialization, noise calibration on tuning data, and performance evaluation.

The project focuses on single-robot localization rather than simultaneous localization and mapping (SLAM) or cooperative multi-robot localization.

## Repository Structure

```text
CS587-Robot-Localization/
│
├── data/
│   ├── raw/
│   │   └── MRCLAM_Dataset1/
│   └── processed/
│
├── notebooks/
├── src/
├── figures/
├── tests/
├── requirements.txt
├── .gitignore
└── README.md
```

### Directory Descriptions

| Directory | Purpose |
|---|---|
| data/raw/ | Original MRCLAM dataset |
| data/processed/ | Preprocessed tuning and testing datasets |
| notebooks/ | Exploratory analysis and experiments |
| src/ | Localization algorithm implementations |
| figures/ | Generated plots and visualizations |
| tests/ | Implementation and validation tests |

## Development Environment

- Python 3.13
- Visual Studio Code
- Jupyter Notebook
- Git and GitHub

### Python Libraries

- NumPy
- SciPy
- Pandas
- Matplotlib
- Jupyter
- IPykernel
- Pytest

## Installation and Setup

### 1. Clone the repository

```bash
git clone <repository-url>
cd CS587-Robot-Localization
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Activate the virtual environment

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Linux/macOS:

```bash
source .venv/bin/activate
```

### 4. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 5. Verify installation

```bash
python -c "import numpy, scipy, matplotlib, pandas; print('All imports successful')"
```

## Project Roadmap

- [x] Create GitHub repository
- [x] Download MRCLAM Dataset 1
- [x] Configure development environment
- [x] Establish repository structure
- [ ] Exploratory data analysis
- [ ] Robot selection
- [ ] Data preprocessing and synchronization
- [ ] Prepare tuning and testing segments
- [ ] Implement dead reckoning
- [ ] Implement Extended Kalman Filter
- [ ] Implement Batch MAP Estimation
- [ ] Implement Robust MAP Estimation
- [ ] Conduct comparative experiments
- [ ] Evaluate and visualize results
- [ ] Prepare final report and presentation

## Evaluation Metrics

The localization methods will be evaluated using:

- Position Root Mean Square Error (RMSE)
- Orientation Root Mean Square Error (RMSE)
- Computational runtime
- Performance during landmark observation gaps
- Robustness to corrupted measurements

## Project Status

This project is currently under development as part of the CS587 course.

The initial development environment and dataset setup have been completed. Exploratory data analysis and localization algorithm development are the next stages.
