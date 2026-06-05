# VGAE_HDBSCAN_NSCLC

Unsupervised identification of candidate transcriptional driver genes in non-small cell lung cancer (NSCLC) using Variational Graph Autoencoders (VGAE) and HDBSCAN.

# Overview

This repository contains the source code used in the study:

"Unsupervised Identification of Transcriptional Drivers in NSCLC via Variational Graph Autoencoders and Structural Outlier Detection"

The proposed framework integrates:

_ Gene co-expression network construction
_ Variational Graph Autoencoder (VGAE)
_ HDBSCAN clustering
_ Structural outlier detection
_ Candidate driver gene discovery

# Repository Structure

_ Create_gene_graph_Github.ipynb
  Construction of the gene co-expression network.

_ Hdbscan_VGAE_Github.ipynb
  VGAE training, embedding generation, HDBSCAN clustering, and candidate gene identification.

# Dataset

GEO accession:

[GSE119911](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE119911)

# Requirements

Python 3.10+

Main packages:

- numpy
- pandas
- scipy
- networkx
- scanpy
- torch
- torch_geometric
- scikit-learn
- hdbscan
- matplotlib
- seaborn

# Citation

If you use this repository, please cite the associated manuscript.

# Author

Roghayeh Sadeghi
Islamic Azad University, Karaj Branch
Iran
