# Expectation Maximization (EM) Algorithm Implementation

An implementation of the Expectation–Maximization (EM) algorithm from sctrach for latent variable models — e.g. Gaussian Mixture Models (GMMs), clustering, or models with missing data.

# Overview

The EM algorithm is a generic iterative method to find maximum likelihood (or maximum a posteriori) estimates in models with latent (hidden) variables or incomplete data. It alternates between:

* E-step (Expectation): computing the expected value of the latent variables given the current parameter estimates
* M-step (Maximization): updating the parameters by maximizing the expected complete-data log-likelihood

My implementation applies the EM algorithm to Gaussian Mixture Models (GMMs), in which component membership is latent. The EM algorithm has broad uses in clustering, semi-supervised models, missing data imputation, and probabilistic modeling.

For implementation and results see: expectation_maximization_algorithm.ipynb
