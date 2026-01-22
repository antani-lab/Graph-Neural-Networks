This repository contains the notebooks for implementations of the CLIP-HGNN as ranker for cross-modal retrieval of chest x-ray studies.
(1) faiss_retrieval.ipynb: demonstrates how to load the pretrained BiomedCLIP image and text encoders, encode the image and report, and store the embeddings into FAISS vector indices for baseline retrieval.
(2) GNN_retrieval_train_test.ipynb: demonstrates the pipeline to load the pretrained BiomedCLIP encoders, define the kNN graph structure for heterogeneous data (image & text), load the image-text pairs from a designated folder, then train the CLIP-HGNN ranker.
(3) GNN_retrieval_7fold_cross_validation.ipynb: demonstrates the pipeline to organize the ablation tests in a 7-fold cross-validation manner. Note: a single run per fold will take 2-3 hours on a L4 (24G RAM) GPU.
(4) GNN_ranker_cross-dataset_validation.ipynb: demostrates the pipeline to load the trained CLIP-HGNN to perform cross-database transfer validation (OpenI <--> MIMIC-CXR).
