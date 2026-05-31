# Circuit Solver

Circuit Solver is a full-stack circuit analysis platform that enables users to design electrical circuits and automatically obtain analytical solutions using graph-theoretic network analysis and symbolic computation techniques.

The project integrates Circuit Theory, Graph Theory, Laplace Transform methods, and Full-Stack Development to provide an automated environment for analyzing electrical networks and obtaining voltage/current responses.

---

## Overview

Circuit Solver converts an electrical circuit into a graph representation and performs systematic network analysis to generate circuit equations, solve them symbolically, and compute time-domain responses.

The application automates the complete workflow of circuit analysis, eliminating the need for manual matrix generation and equation solving.

---

## Features

### Circuit Modeling
- Create custom electrical circuits
- Support for:
  - Resistors (R)
  - Capacitors (C)
  - Inductors (L)
  - Voltage Sources
  - Current Sources

### Graph-Based Network Analysis
- Automatic graph construction
- Node and branch identification
- Spanning tree generation
- Co-tree generation

### Matrix Generation
- Incidence Matrix
- Tie-Set Matrix
- Cut-Set Matrix

### Automated Equation Formation
- Kirchhoff's Current Law (KCL)
- Kirchhoff's Voltage Law (KVL)
- Component constitutive equations

### Symbolic Solving
- Laplace-domain circuit analysis
- Symbolic equation solving
- Analytical voltage expressions
- Analytical current expressions

### Time-Domain Analysis
- Inverse Laplace Transformation
- Transient response calculation
- Numerical evaluation of results

---

## Technology Stack

### Frontend
- React
- Vite
- Axios
- KaTeX

### Backend
- Node.js
- Express.js

### Solver Engine
- Python
- SymPy
- NumPy
- SciPy
- NetworkX
- Matplotlib

---

## System Architecture

User Interface (React)
↓
Backend API (Node.js + Express)
↓
Python Solver Engine
↓
Graph Construction
↓
Network Matrix Generation
↓
Equation Formulation
↓
Laplace-Domain Analysis
↓
Symbolic Solution
↓
Time-Domain Response

---

## Working Principle

### 1. Circuit Construction

The user creates an electrical network using supported circuit elements.

### 2. Graph Generation

The circuit is represented as a graph where:

- Nodes represent circuit junctions
- Edges represent electrical components

### 3. Topology Analysis

The solver identifies:

- Tree branches (Twigs)
- Co-tree branches (Links)

and generates the network topology required for analysis.

### 4. Matrix Formation

The following matrices are generated automatically:

#### Incidence Matrix
Represents node-to-branch connectivity.

#### Tie-Set Matrix
Represents independent loop equations based on KVL.

#### Cut-Set Matrix
Represents independent node equations based on KCL.

### 5. Equation Generation

Circuit equations are automatically formulated using:

- Kirchhoff's Current Law
- Kirchhoff's Voltage Law
- Element equations

### 6. Laplace-Domain Analysis

Circuit elements are transformed into the s-domain to simplify differential equations into algebraic equations.

Examples:

- Resistor: V(s) = R·I(s)
- Inductor: V(s) = sL·I(s)
- Capacitor: I(s) = sC·V(s)

### 7. Symbolic Solution

The generated equations are solved symbolically using SymPy to obtain exact analytical expressions.

### 8. Time-Domain Conversion

Inverse Laplace Transform is applied to obtain voltage and current responses in the time domain.

---

## Project Structure

```text
Circuit-Solver/
│
├── client/
│   ├── src/
│   └── public/
│
├── server/
│   └── server.js
│
├── engine/
│   ├── solver.py
│   ├── graph/
│   ├── matrices/
│   ├── equations/
│   ├── laplace/
│   ├── solver/
│   └── visualization/
│
└── README.md
```

---

## Installation

### Clone the Repository

```bash
git clone <repository-url>
cd Circuit-Solver
```

### Install Frontend Dependencies

```bash
cd client
npm install
```

### Install Backend Dependencies

```bash
cd ../server
npm install
```

### Install Python Dependencies

```bash
pip install -r requirements.txt
```

---

## Running the Application

### Start Backend Server

```bash
cd server
node server.js
```

### Start Frontend Application

```bash
cd client
npm run dev
```

Open the local development URL displayed in the terminal.

---

## Applications

- Circuit Theory Education
- Electrical Network Analysis
- RLC Circuit Analysis
- Symbolic Circuit Solving
- Engineering Coursework
- Academic Research
- Verification of Manual Calculations

---

## Skills Demonstrated

This project demonstrates practical knowledge in:

- Circuit Theory
- Network Topology
- Graph Theory
- Kirchhoff's Laws
- Laplace Transforms
- Symbolic Mathematics
- Numerical Computing
- React Development
- Backend API Development
- Scientific Python Programming
- Full-Stack Application Development

---

## Future Enhancements

- AC Steady-State Analysis
- Frequency Response Analysis
- Bode Plot Generation
- SPICE Netlist Import
- Dependent Source Support
- State-Space Analysis
- Power System Network Modeling
- Multi-Circuit Simulation Support

---

## Learning Outcomes

Through this project, users can understand:

- Circuit representation using graphs
- Network matrix generation techniques
- KCL and KVL based equation formulation
- Laplace-domain circuit analysis
- Symbolic mathematics in engineering applications
- Automated electrical network solving

---

## License

This project is developed for educational, academic, and research purposes.