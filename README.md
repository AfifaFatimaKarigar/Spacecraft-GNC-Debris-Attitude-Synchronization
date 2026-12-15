# Spacecraft GNC Simulator
### Autonomous Attitude Synchronization with Tumbling Space Debris in Low Earth Orbit

## Overview

The Spacecraft GNC Simulator is a physics-based simulation platform developed to study autonomous spacecraft attitude synchronization with an uncooperative, tumbling space debris object in Low Earth Orbit (LEO).

The system models two spacecraft: a controlled chaser vehicle and a freely tumbling target representing orbital debris. It implements spacecraft rigid-body dynamics, orbital propagation, attitude estimation, feedback control, and reaction-wheel actuation within a closed-loop simulation environment.

The platform allows users to configure and compare different Guidance, Navigation and Control (GNC) strategies while evaluating attitude synchronization performance under sensor noise, environmental perturbations, and uncertain initial conditions.

An interactive Streamlit dashboard provides orbital-state information, attitude synchronization analysis, 3D visualization, Monte Carlo robustness evaluation, and data provenance.

## Key Features

### 1. Multiple Attitude Control Algorithms

Four control strategies are implemented:

- **Proportional-Derivative (PD):** Quaternion-feedback attitude control.
- **Linear Quadratic Regulator (LQR):** Optimal feedback control based on a linearized attitude error model.
- **Model Predictive Control (MPC):** Finite-horizon constrained control using a projected-gradient optimization approach.
- **Sliding Mode Control (SMC):** Robust nonlinear control for attitude synchronization.

### 2. Spacecraft Dynamics

- Quaternion-based attitude representation.
- Euler's rigid-body rotational equations.
- Quaternion kinematics.
- Orbital and attitude state propagation.
- Numerical integration using RK45/DOP853 methods.

### 3. Orbital and Environmental Modelling

- Live orbital state acquisition through CelesTrak Two-Line Element (TLE) data.
- SGP4/SDP4 orbital propagation.
- Earth gravity modelling with J2, J3 and J4 harmonics.
- Atmospheric drag modelling using NRLMSISE-00-class atmospheric modelling.
- Solar Radiation Pressure (SRP).
- Third-body gravitational perturbations.
- Space-weather-driven atmospheric inputs.

### 4. Navigation and State Estimation

- Simulated attitude and angular-rate measurements.
- Configurable sensor noise.
- Multiplicative Extended Kalman Filter (MEKF).
- Estimated target attitude and angular velocity.

### 5. Actuator Modelling

- Reaction-wheel assembly.
- Torque saturation.
- Angular momentum constraints.
- Simplified momentum-dumping policy.

### 6. Robustness and Performance Analysis

- Monte Carlo simulation.
- Initial-condition uncertainty analysis.
- Inertia uncertainty analysis.
- Attitude synchronization error.
- Angular velocity error.
- Settling-time evaluation.
- Stability and Lyapunov-candidate analysis.

### 7. Machine Learning-Based Prediction

An optional LSTM-based tumble predictor forecasts future target angular velocity using previously propagated attitude dynamics.

The predictor supports:
- Sequence-based angular velocity forecasting.
- Online, session-specific model training.
- Predictive and feedforward control research.
- Linear extrapolation fallback when PyTorch is unavailable.

## System Architecture

The simulator is organized into the following computational modules:

1. **Data Acquisition:** Retrieves orbital TLE and space-weather information.
2. **Environmental Modelling:** Computes gravity, atmospheric drag, and external perturbations.
3. **Spacecraft Dynamics:** Propagates translational and rotational states.
4. **Navigation:** Simulates measurements and estimates the target's attitude state.
5. **Control:** Computes commanded control torques using the selected controller.
6. **Actuation:** Applies reaction-wheel constraints and torque saturation.
7. **Performance Analysis:** Evaluates synchronization, stability, and robustness.
8. **Visualization:** Displays orbital states, attitude behaviour, and simulation results.

## Simulation Workflow

The closed-loop simulation follows this sequence:

1. Acquire the target's orbital state.
2. Initialize the chaser and target spacecraft.
3. Propagate the target's rotational dynamics.
4. Generate target attitude and angular-rate measurements.
5. Estimate the target state using the navigation module.
6. Calculate attitude and angular velocity errors.
7. Generate control torque using the selected GNC algorithm.
8. Apply actuator constraints.
9. Propagate both spacecraft states.
10. Evaluate synchronization performance and stability.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Numerical Computing | NumPy, SciPy |
| Orbital Mechanics | SGP4, Skyfield |
| Environmental Modelling | PyMSIS |
| Data Acquisition | Requests, NASA/NOAA-related space-weather data |
| Visualization | Plotly |
| Interactive Dashboard | Streamlit |
| Machine Learning | PyTorch (optional LSTM) |
| Testing | Pytest |

## Repository Structure

```text
Spacecraft-GNC-Debris-Attitude-Synchronization/
│
├── analysis/
│   ├── logger.py
│   ├── monte_carlo.py
│   └── stability_metrics.py
│
├── app/
│   ├── streamlit_app.py
│   ├── plots.py
│   └── viz3d.py
│
├── data/
│   ├── debris_catalog.py
│   ├── spaceweather_fetcher.py
│   ├── tle_fetcher.py
│   └── tle_propagation.py
│
├── dynamics/
│   ├── integrator.py
│   ├── rigid_body.py
│   └── spacecraft.py
│
├── environment/
│   ├── atmosphere_model.py
│   ├── gravity_model.py
│   └── perturbations.py
│
├── gnc/
│   ├── controllers/
│   │   ├── pd_controller.py
│   │   ├── lqr_controller.py
│   │   ├── mpc_controller.py
│   │   └── sliding_mode_controller.py
│   │
│   ├── actuators.py
│   ├── closed_loop.py
│   ├── error_dynamics.py
│   └── navigation.py
│
├── ml/
│   └── tumble_predictor.py
│
├── tests/
│   ├── test_gravity_and_control.py
│   └── test_rigid_body.py
│
├── requirements.txt
└── README.md
```

## Installation and Execution

### Prerequisites

- Python 3.10 or later
- pip package manager
- Internet connection for live orbital and space-weather data retrieval

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/Spacecraft-GNC-Debris-Attitude-Synchronization.git
```

### 2. Navigate to the project directory

```bash
cd Spacecraft-GNC-Debris-Attitude-Synchronization
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**Linux/macOS**
```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Launch the simulator

```bash
streamlit run app/streamlit_app.py
```

The interactive dashboard will be available through the local Streamlit URL displayed in the terminal.

### 6. Run tests

```bash
pytest tests/ -v
```

## Data Sources and Provenance

The simulator distinguishes between live external data, literature-derived parameters, and physically propagated simulation states.

| Parameter | Data source / methodology |
|---|---|
| Orbital position and velocity | CelesTrak TLE + SGP4 |
| Atmospheric inputs | NOAA SWPC space-weather observations |
| Earth gravity constants | WGS84/EGM96-based gravity model |
| Initial debris tumble conditions | Literature-derived estimates |
| Attitude evolution | Numerically integrated rigid-body dynamics |
| Debris inertia | Representative literature-derived object-class estimates |

**Important:** Public orbital catalogues do not generally provide real-time debris attitude telemetry. Therefore, the target's initial tumble parameters are literature-derived estimates, while its subsequent rotational behaviour is physically simulated. The simulator does not claim to retrieve actual debris attitude telemetry.

## Current Limitations

- Orbital reference-frame transformations are simplified; TEME states are used directly as ECI approximations.
- Debris inertia properties are representative estimates rather than object-specific flight telemetry.
- Atmospheric and environmental models have documented approximations.
- The MPC implementation uses an in-house projected-gradient optimization method.
- The MEKF is a compact simulation implementation, not a flight-qualified navigation filter.

## Future Development

Potential extensions include:

- Predictive attitude control using learned tumble dynamics.
- Advanced sensor-fusion algorithms.
- Improved relative navigation and proximity-operation modelling.
- Adaptive and robust control strategies.
- More comprehensive actuator and momentum-management modelling.
- Hardware-in-the-loop testing.

## Disclaimer

This project is an academic aerospace engineering simulation platform. Its models and results are intended for engineering experimentation, educational use, and preliminary GNC analysis. It is not a flight-certified spacecraft guidance or control system.

---

**Exploring autonomous spacecraft control through orbital mechanics, estimation, and intelligent control systems.**
