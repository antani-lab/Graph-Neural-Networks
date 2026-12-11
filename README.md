# Heterogeneous Graph Reasoning for Clinical Evidence Retrieval From Chest X-Rays and Radiology Reports

**Authors:** Zhaohui Liang, Niccolo Marini, Sivaramakrishnan Rajaraman, Zhiyun Xue, and Sameer Antani

**Publication:** *IEEE Access* (2026) · [DOI: 10.1109/ACCESS.2026.3751574](https://doi.org/10.1109/ACCESS.2026.3751574) · [Full text and published abstract on PubMed Central](https://pmc.ncbi.nlm.nih.gov/articles/PMC13850941/)

## Abstract summary

The study uses a heterogeneous graph to rerank chest X-rays and radiology reports retrieved by a frozen BiomedCLIP model. For each query, the graph connects candidate images and reports with pathology labels and normal and abnormal triage concepts. The model learns to pass information across these relations using supervision for image-report alignment, pathology labels, and triage.

On Open-i, the method improved the quality of the top-ranked results, with little change in recall deeper in the list. Gains on MIMIC-CXR-JPG were smaller and limited to some measures. On the external MIDRC COVID-19 cohort, the graph did not improve zero-shot image-to-image severity ranking over BiomedCLIP. With 200 candidates and precomputed embeddings, graph refinement added less than 20 ms per query.

## Repository notebooks

This repository contains the notebooks for implementations of the CLIP-HGNN as ranker for cross-modal retrieval of chest x-ray studies. <p>
(1) faiss_retrieval.ipynb: demonstrates how to load the pretrained BiomedCLIP image and text encoders, encode the image and report, and store the embeddings into FAISS vector indices for baseline retrieval. <p>
(2) GNN_retrieval_train_test.ipynb: demonstrates the pipeline to load the pretrained BiomedCLIP encoders, define the kNN graph structure for heterogeneous data (image & text), load the image-text pairs from a designated folder, then train the CLIP-HGNN ranker. <p>
(3) GNN_retrieval_7fold_cross_validation.ipynb: demonstrates the pipeline to organize the ablation tests in a 7-fold cross-validation manner. Note: a single run per fold will take 2-3 hours on a L4 (24G RAM) GPU. <p>
(4) GNN_ranker_cross-dataset_validation.ipynb: demostrates the pipeline to load the trained CLIP-HGNN to perform cross-database transfer validation (OpenI <--> MIMIC-CXR). <p>
