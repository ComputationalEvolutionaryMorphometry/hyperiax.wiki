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
Hyperiax is a tool for tree traversal and large-scale parallel computations over trees. Initially, Hyperiax was designed specifically for phylogenetic analysis of biological shape data. It is integrated with [JAXGeometry](https://bitbucket.org/stefansommer/jaxgeometry/src/main/), a computational differential geometry toolbox implemented in JAX. However, Hyperiax's messaging system and operations are general and they can be applied for use in other contexts where fast tree-level computations are necessary.

Hyperiax relies on JAX and Just-in-Time (JIT) compilation to enable high-performance, parallel simulations and other computations on trees with various structures.

Hyperiax was inspired by the backwards filtering, forward guiding approach described in
* [Introduction to Automatic Backward Filtering Forward Guiding](https://arxiv.org/abs/2203.04155)
* [Automatic Backward Filtering Forward Guiding for Markov processes and graphical models](https://arxiv.org/abs/2010.03509)

## What is Hyperiax for
Hyperiax enables tree traversal and computations over tree given functions for the message passing and edge and node specific computations. We currently exemplify this with the following examples:
* MCMC sampling
* Mean estimation
* LDDMM alignment/PCA

## Why JAX
Here's a [discussion](https://www.assemblyai.com/blog/why-you-should-or-shouldnt-be-using-jax-in-2023/) on some of the main features of JAX that we prefer to utilize in Hyperiax, including JIT and automatic parallelization. 