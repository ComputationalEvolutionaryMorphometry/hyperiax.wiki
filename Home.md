# Welcome to the Hyperiax Wiki!

Home
1. [What is Hyperiax?](#what-is-hyperiax)
2. [What is Hyperiax for?](#what-is-hyperiax-for)
3. [Why JAX?](#why-jax)

[[Getting started]]
1. Build a tree
2. Create your tree functions and execute them
3. Save the tree and load it

[[Examples]]
* [Phylogenetic mean estimation](https://github.com/ComputationalEvolutionaryMorphometry/hyperiax/blob/main/examples/mean_estimation.ipynb)
* [Hidden Markov model estimation](https://github.com/ComputationalEvolutionaryMorphometry/hyperiax/blob/main/examples/hmm.ipynb)
* [MCMC parameter estimation on the whole tree](https://github.com/ComputationalEvolutionaryMorphometry/hyperiax/blob/main/examples/mcmc_Gaussian_BFFG.ipynb)
* [LDDMM alignment of shapes through the whole tree](https://github.com/ComputationalEvolutionaryMorphometry/hyperiax/blob/main/examples/upwards_lddmm.ipynb)


## What is Hyperiax
Hyperiax is an advanced tool for simulating phylogenetic trees and performing statistical analyses on them based on biological data such as genetic and morphological information. This tool is designed to provide researchers with comprehensive features and functionalities for working with biological data, including customization of message-passing operations within the tree.

Hyperiax relies on JAX and Just-in-Time (JIT) compilation to enable high-performance, parallel simulations and other computations on trees with various structures. This allows you to quickly and efficiently generate simulations of phylogenetic trees that accurately represent the underlying biological data. Additionally, Hyperiax provides a user-friendly interface that allows you to visualize and explore the simulations you generate.

Our examples of shape analysis rely on [JAXGeometry](https://bitbucket.org/stefansommer/jaxgeometry/src/main/), which is a framework for geometric statistics and differential geometry algorithms using JAX. 

Hyperiax is inspired by the following literature and resources, which are all appreciated:
* [Introduction to Automatic Backward Filtering Forward Guiding](https://arxiv.org/abs/2203.04155)

## What is Hyperiax for
Hyperiax supports tree-level execution of different kinds of algorithms that you can specify to speed them up. We provided the following examples:
* MCMC sampling
* Mean estimation
* LDDMM alignment/PCA

## Why JAX
Here's a [discussion](https://www.assemblyai.com/blog/why-you-should-or-shouldnt-be-using-jax-in-2023/) on some of the main features of JAX that we prefer to utilize in Hyperiax, including JIT and automatic parallelization. 