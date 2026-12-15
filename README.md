# Spectral clustering

A MATLAB implementation of spectral clustering, tested on two datasets whose clusters are not simple round blobs: Circle and Spiral. Homework project at Politecnico di Torino, January 2025. **[Read the report (PDF)](report/spectral_clustering_report.pdf)**

## Method

1. Build a k-nearest-neighbour similarity graph with Gaussian weights.
2. Compute the unnormalized graph Laplacian, L = D − W.
3. Count the eigenvalues close to zero to choose the number of clusters.
4. Run k-means on the matching eigenvectors.

The script repeats this for k = 10, 20 and 40, then plots plain k-means and single linkage on the same data for comparison.

## Findings

- In most cases the method recovered the correct clusters. With k = 10 it found three in both datasets.
- Larger neighbourhoods made the clusters harder to separate. At k = 40 some divisions no longer matched the true structure.
- The eigenvalue threshold matters: it was chosen by inspecting the eigenvalue plots for each dataset and k.

## Running it

You need MATLAB R2021a or later with the Statistics and Machine Learning Toolbox. From the project folder, run:

```matlab
spectral_clustering
```

## Authors

Brian Facundo Morales Condorpocco and Andrea Spinnicchia.
