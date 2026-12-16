# Todd Blacklaw – Applied Physics & Systems Portfolio

A curated collection of academic and personal projects demonstrating applied expertise in **computational physics**, **scientific programming**, and **hardware-integrated system design**.

---

## About Me

I’m a final-year **MPhys Physics student at Heriot-Watt University** (graduating 2027), with a technical focus on **Quantum Communications**, **Numerical Modelling**, and **Systems Engineering**.

My work blends experimental physics with high-level programming to build reliable, scalable, and insight-driven scientific tools. I’m currently looking for **PhD research positions in quantum technologies** starting in 2027.

---

## Featured Projects – Quantum Communications & Computational Physics

### Optical Injection Locking QKD Transmitter
**5th Year MPhys Research Project (in progress) — supervised by Dr Ross Donaldson**

- **Objective:** Build a modulator-free QKD transmitter at 852 nm in which a gain-switched slave laser is injection-locked to a master laser, so the master's current steps encode phase for COW, DPS and phase-encoded BB84.
- **Key Skills:** Laser characterisation, injection locking, instrument automation, time-tagged photon counting, QKD protocol analysis.
- **Tools/Tech:** Python, lab instrumentation, time-tagging hardware
- **Repo:** [5th-year-project--OIL](https://github.com/Toddb2/5th-year-project--OIL)

---

### Quantum Key Distribution (QKD) with Atmospheric Modelling  
**4th Year MPhys Research Project**

An integrated research project combining atmospheric physics simulation with quantum hardware deployment.

- **Objective:** Develop a scalable QKD testbed using **Free-Space Optical (FSO)** communication and simulate signal degradation due to atmospheric turbulence using radiative transfer models.
- **Key Skills:** Systems Integration, Inter-Process Communication (Java/Python), Numerical Simulation, Scientific Workflow Management.
- **Tools/Tech:** Python, Java, `libRadtran`, Linux, Git, IRNAS Koruza FSO hardware.

---

### Lennard-Jones Potential Simulation with ML Parameter Estimation

A simulation and predictive analytics project bridging classical molecular dynamics with modern ML techniques.

- **Objective:** Model 2D particle interactions via the Lennard-Jones potential. Integrate a machine learning pipeline to estimate potential parameters from dynamic data.
- **Key Skills:** Numerical Modelling, Scientific Data Handling, Machine Learning for Physical Systems.
- **Tools/Tech:** Python, NumPy, PyTorch, scikit-learn  
- **Code:** [`lennardJonesMdl.py`](academic/lennardJonesMdl.py)

---

### Ising Model Simulation – Critical Temperature Detection

A foundational physics simulation exploring phase transitions using statistical mechanics principles.

- **Objective:** Use the Metropolis algorithm to simulate the 2D Ising model, examining temperature-dependent magnetic ordering.
- **Key Skills:** Monte Carlo Methods, Data Visualization, Thermodynamic Analysis.
- **Tools/Tech:** Python, NumPy, Matplotlib  
- **Code:** [`isingmodel.py`](academic/isingmodel.py)

---

## Independent Quantum Projects (2026)

Four self-directed projects in quantum photonics and quantum information. Each one reproduces a published result first, checks it against the literature in a validation table, and then extends it. Two include experiments run on IBM quantum hardware.

### Spectral Purity of Photon Pairs from Engineered Crystals
- **Objective:** Simulate the joint spectral amplitude of SPDC photon pairs and show how Gaussian domain engineering raises heralded-photon purity from the sinc-limited 0.80 to 0.993 in PPKTP; quantify why bulk LiTaO₃ cannot give pure photons at 1550 nm.
- **Key Skills:** Nonlinear optics, Sellmeier dispersion modelling, SVD/Schmidt decomposition, Monte Carlo fabrication-error analysis.
- **Tools/Tech:** Python, NumPy, SciPy, Matplotlib
- **Repo:** [photon-pair-spectral-purity](https://github.com/Toddb2/photon-pair-spectral-purity)

### Satellite and Drone QKD Link Model
- **Objective:** Predict secure key per pass for a LEO satellite downlink and a drone link at 785, 852 and 1550 nm, extending my 4th-year libRadtran modelling to slant paths.
- **Key Skills:** Optical link budgets, truncated-Gaussian diffraction, decoy-state BB84 (asymptotic and finite-key), sensitivity analysis.
- **Tools/Tech:** Python, `libRadtran`, NumPy, SciPy
- **Repo:** [satellite-qkd-link-model](https://github.com/Toddb2/satellite-qkd-link-model)

### Quantum-Enhanced Phase Estimation with Photon Loss
- **Objective:** Find when NOON and other quantum states beat coherent light for phase estimation once photons are lost, and measure GHZ parity fringes on IBM hardware.
- **Key Skills:** Quantum and classical Fisher information, loss channels, Cramér–Rao bounds, hardware experiment design.
- **Tools/Tech:** Python, NumPy, Qiskit, IBM Quantum (`ibm_kingston`)
- **Repo:** [quantum-phase-estimation-loss](https://github.com/Toddb2/quantum-phase-estimation-loss)

### Quantum Error Correction Threshold Study
- **Objective:** Locate repetition and surface-code thresholds under circuit-level noise, validate against exactly known thresholds, and run a three-qubit repetition code on IBM hardware.
- **Key Skills:** Stabiliser codes, detector error models, minimum-weight perfect matching, finite-size scaling.
- **Tools/Tech:** Python, Stim, PyMatching, Sinter, Qiskit
- **Repo:** [qec-threshold-study](https://github.com/Toddb2/qec-threshold-study)

---

## Experimental Systems & Instrumentation

### Resolution & Magnification Estimation for Custom Microscopy

Applied image processing techniques to evaluate optical system performance.

- **Objective:** Calculate the effective resolution and magnification of a custom-built microscope using Gaussian fitting and numerical differentiation of test target intensity profiles.
- **Tools/Tech:** Python, NumPy, Matplotlib, SciPy, scikit-image  
- **Code:** [`resolution.py`](academic/resolution.py)

---

## Early Development Work

Foundational projects from earlier in my learning journey—demonstrating proficiency in front-end and basic algorithmic design.

- **Todo List App**  
  *React, CSS* — A simple state-managed front-end application with custom UI styling.

- **Chess Game**  
  *HTML, CSS, JavaScript (jQuery)* — An interactive board game implementing core rules and move logic.

---

## Contact & Professional Links

| Platform     | Link |
|--------------|------|
| **Email**    | [todd.blacklaw@gmail.com](mailto:todd.blacklaw@gmail.com) |
| **LinkedIn** | [linkedin.com/in/todd-blacklaw](https://www.linkedin.com/in/todd-blacklaw/) |

---

*Thank you for visiting! I’m always open to collaborations or research opportunities related to quantum systems, scientific software, and applied physics.*

