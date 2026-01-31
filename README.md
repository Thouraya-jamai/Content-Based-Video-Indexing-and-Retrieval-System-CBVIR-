# Content-Based Video Indexing and Video-to-Video Retrieval (CBVIR)

## Project Overview

This repository contains the code developed as part of my **Master’s Thesis**, focused on designing, implementing, and evaluating an **end-to-end Content-Based Video Indexing and Video-to-Video Retrieval (CBVIR) system**.

The core objective of this work is to systematically **compare multiple retrieval pipelines**, each composed of different **feature extraction strategies, temporal modeling techniques, and indexing methods**, in order to identify **the most effective pipeline for video-to-video retrieval**.

This project follows a research-driven and experimental approach, where multiple methods are tested, evaluated, and compared both quantitatively and qualitatively.


## Global Methodology

The overall workflow of this project follows a systematic pipeline that transforms raw videos into meaningful embeddings, enabling effective video-to-video retrieval. The main stages of the methodology are as follows:

    1. Preprocessing (Common to All Pipelines)
    2. Keyframe Extraction(For Specific Pipelines)
    3. feature Extraction(Common to All Pipelines)
    4. Indexing and retrieval (Common to All Pipelines)
    5. Evaluation (pipeline-specific)

  The project is structured around three main pipelines, all sharing a common preprocessing stage, followed by pipeline-specific feature extraction and indexing strategies.
  Three main pipelines were designed and evaluated:

**Pipeline 1**: Keyframe Extraction → VGG16 + ConvLSTM for feature extraction → multiple indexing methods(FAISS and Annoy) → select best indexing method → Evaluate the pipeline.

**Pipeline 2**: Keyframe Extraction → ResNet50 + ConvLSTM for feature extraction → multiple indexing methods(FAISS and Annoy) → select best indexing method → Evaluate the pipeline.

**Pipeline 3**: I3D → multiple indexing methods(FAISS and Annoy) → select best indexing method → Evaluate the pipeline.


## Project Structure

The repository is organized as follows:

**preprocessing/** → Contains scripts for preprocessing videos 

**keyframe_extraction/** → Contains scripts implementing 4 keyframe extraction methods and their evaluations

**split_data/** → Contains a script for splitting the dataset into train/test sets

**feature_extraction_indexing_pipelines/** → Contains three subfolders for each retrieval pipeline:

    pipeline1/ → Full pipeline 1 implementation and its evaluation (VGG16 + ConvLSTM + FAISS/Annoy)

    pipeline2/ → Full pipeline 2 implementation and its evaluation (ResNet50 + ConvLSTM + FAISS/Annoy)

    pipeline3/ → Full pipeline 3 implementation and its evaluation (I3D + FAISS/Annoy)

**requirements.txt** → Python dependencies for the project

**README.md** → Project documentation

**.gitignore** → Git ignore file
 

 ## Dataset
This project uses the **UCF11 action recognition dataset**, which consists of **1,600 short video clips** spanning **11 different action categories** such as basketball shooting, biking, and diving. The dataset provides a diverse set of real-world videos suitable for evaluating content-based video retrieval systems.