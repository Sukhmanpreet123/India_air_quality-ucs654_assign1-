# Probability Density Function Learning Assignment-1

## Overview
This project implements a non-linear transformation on Air Quality Index (NO2) data and learns the parameters of a probability density function (PDF) for the transformed variable. 

## Methodology

### 1. Data Preprocessing & Transformation
The input feature $x$ (NO2 levels) was transformed into a new variable $z$ using a non-linear function.

**Transformation Formula:**
$$z = T_r(x) = x + a_r \sin(b_r x)$$

Where parameters $a_r$ and $b_r$ are derived as follows:
- $a_r = 0.05 \times (r \mod 7)$
- $b_r = 0.3 \times (r \mod 5 + 1)$

### 2. Parameter Estimation (PDF Learning)
We modeled the probability density function $\hat{p}(z)$ as:
$$\hat{p}(z) = c \cdot e^{-\lambda(z-\mu)^2}$$

This function is mathematically equivalent to a **Gaussian (Normal) Distribution**:
$$f(z) = \frac{1}{\sigma\sqrt{2\pi}} e^{-\frac{1}{2}\left(\frac{z-\mu}{\sigma}\right)^2}$$

By comparing the two equations, we derived the parameters using **Maximum Likelihood Estimation (MLE)** on the transformed data $z$:
- $\mu$ is the **Mean** of $z$.
- $\lambda = \frac{1}{2\sigma^2}$ (where $\sigma$ is the standard deviation of $z$).
- $c = \frac{1}{\sigma\sqrt{2\pi}}$.

## Results

### Learned Parameters
The calculated parameters are:

| Parameter | Value |
|-----------|-------|
| **Mean ($\mu$)** | [25.807433312344635] |
| **Lambda ($\lambda$)** | [0.001460149319761285] |
| **Constant ($c$)** | [0.02155875608156821] |
