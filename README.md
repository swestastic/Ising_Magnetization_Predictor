# Ising Model Magnetization Predictor

This Python notebook using Scikit-Learn's Decision Tree Regressor to predict the magnetization of a given configuration of an Ising model lattice.

## Overview

This project demonstrates how decision tree regression can be applied to predict physical properties of statistical mechanical systems. Given snapshots of the Ising model at various temperatures, the model learns to predict the system's magnetization without explicit calculation.

## Methods

Using NumPy, we first create a randomized lattice system. We then use data from previous simulations as a benchmark for convergence, where we use a rolling average of $1000$ measurements to determine when the average system energy is within $0.01$ of our expected result. Using a Numba-accelerated Metropolis-Hastings algorithm, we generate snapshots of the Ising sytem in equilibrium to collect training and testing data for the model.

In initial work, the model is trained on $10^5$ unique, uncorrelated snapshots of a square lattice Ising model with $N=100$ and $J=1.0$, out of a possible $2^{N} \approx 1.267\text{e}30$ unique configurations. A note is that not all configurations are easily accessible by the system on short timescales, so the number of reasonably accessible configurations is notably smaller than $2^{N}$.

## Results

We see that the model is able to predict the magnetization of the system with a mean absolute error of $0.0438$. This may be able to be improved using a larger training dataset, or by suppling additional "features" to the model, such as the energy.

![M_vs_T.png](images/M_vs_T.png)