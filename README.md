# 📘 Project 2 — Demographic Clustering & Streaming Analysis (DDM)
## Overview

This project explores demographic-based clustering and streaming analytics using PySpark.
Households were clustered based on demographic features, and viewing behavior was analyzed both in static datasets and real-time streaming data.

The project combines machine learning, window functions, and Spark Streaming with Kafka.

## Data

Household demographic attributes (numerical + categorical)

TV viewing event logs

Streaming viewing data ingested via Kafka

All data processing and analysis were performed in a distributed environment on Databricks.

## Methodology
## Feature Engineering

Normalized numerical demographic features

Applied one-hot encoding to categorical attributes

Combined all processed features into a unified feature vector per household

Dimensionality Reduction & Clustering

Applied PCA to project demographic features into a lower-dimensional space

Used K-Means clustering to segment households

Computed distances to cluster centroids and ranked households within clusters

Subset Selection

Used Spark Window functions to extract structured household subsets (e.g., every 3rd, every 17th household per cluster)

Viewing Behavior Analysis

Computed station popularity distributions per cluster and subset

Compared cluster-level preferences against the general population using a differential ranking metric

Streaming Analysis

Integrated Spark Streaming with Kafka

Performed incremental aggregation across multiple streaming batches

Reused precomputed demographic clusters to analyze live viewing patterns

Ensured scalability by aggregating metrics rather than raw events

## Technologies Used

Python

PySpark / Spark SQL

MLlib (PCA, K-Means)

Spark Streaming

Kafka

Databricks

## Key Takeaways

Hands-on experience with distributed ML pipelines

Use of window functions for ranked subset extraction

Design of scalable stateful streaming analytics

Integration of batch and streaming workflows
