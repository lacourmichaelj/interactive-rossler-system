# Rossler Attractor System

## Description

This project simulates the Rössler attractor, a nonlinear dynamical system known for producing chaotic behavior from a relatively simple set of differential equations. The system is implemented using Python, FastAPI, Streamlit, and Docker to create an interactive simulation environment for exploring chaotic motion in three dimensions.

The original idea for this project came from a college research project focused on simulating the Rössler attractor in MATLAB. In that project, I experimented with numerical methods, 3-dimensional plotting, and animated trajectory visualization while learning how small changes in system parameters could drastically change long-term behavior.

This updated version modernizes the original project into a deployable application with:
- an API backend
- interactive parameter controls
- real-time visualization
- containerized deployment using Docker

---

## Background

Chaotic behavior describes how small changes in the initial conditions of a system can produce dramatically different outcomes over time. Strange attractors model this type of behavior in complex physical systems such as weather patterns, turbulence, and chemical reactions.

The Rössler attractor is a classic example of a strange attractor discovered by Dr. Otto E. Rössler in 1976.

The system is defined by the equations:

dx/dt = -(y + z)

dy/dt = x + ay

dz/dt = b + z(x - c)

where:
- a, b, and c are system parameters that control the dynamics of the attractor.

Different parameter values can transition the system between relatively stable motion and highly chaotic behavior.

---

## Features

- Interactive Streamlit interface
- Adjustable parameters using sliders
- Adjustable simulation time and step size
- 3D visualization of the attractor
- FastAPI backend
- Numerical integration using RK4
- Dockerized backend deployment
- Dark-themed scientific visualization

---

## Tech Stack

- Python
- NumPy
- FastAPI
- Streamlit
- Matplotlib
- Docker

---

## Demo

### UI View
![Demo](screenshots/demo.png)

### Attractor Visualization
![Demo](screenshots/demo2.png)

---

## Project Structure

```text
rossler-system/
│
├── api/
│   ├── main.py
│   ├── rossler.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── app/
│   ├── app.py
│   └── requirements.txt
│
├── screenshots/
│
└── README.md
```

---

## Run Locally

### 1. Create virtual environment

```bash
python -m venv venv
venv\Scripts\activate
```

---

### 2. Start backend API

```bash
cd api
pip install -r requirements.txt
python -m uvicorn main:app --reload
```

---

### 3. Start Streamlit app

Open a second terminal:

```bash
venv\Scripts\activate
cd app
pip install -r requirements.txt
python -m streamlit run app.py
```

---

## Run with Docker

From the api folder:

```bash
docker build -t rossler-api .
docker run -p 8000:8000 rossler-api
```

Then open:

http://localhost:8000/docs

---

## API Endpoint

POST /simulate

```json
{
  "a": 0.2,
  "b": 0.2,
  "c": 5.7,
  "dt": 0.01,
  "steps": 5000
}
```

The API returns arrays of x, y, and z coordinates representing the simulated trajectory through phase space.

---

## Notes

One of the most interesting observations from the original MATLAB project was how sensitive the system became to parameter changes. Small adjustments to parameters such as c or the simulation time could drastically alter the structure of the attractor, and in some cases even destabilize the numerical simulation entirely.

That same idea is preserved in this updated version through interactive sliders and real-time parameter exploration.

---

## Future Improvements

- Animated trajectory plotting
- Real-time simulation updates
- Fixed-point visualization
- Additional chaotic systems
- Cloud deployment
- GPU acceleration for larger simulations

---

## Author

Michael LaCour
