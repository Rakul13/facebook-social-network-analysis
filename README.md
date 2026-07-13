# Facebook Social Network Analysis

A graph-analytics project examining the structure, connectivity, bridge relationships, and communities within an anonymised Facebook social network using Python and NetworkX.

## Project Overview

This project analyses the Facebook combined edge-list dataset from the Stanford Network Analysis Platform.

The friendship network is represented as an undirected graph. The notebook measures overall network structure, explores the degree distribution, identifies bridge edges using edge betweenness centrality, and compares two community-detection methods.

## Objectives

- Construct an undirected friendship graph from an edge list.
- Measure network size, density, degree, clustering, and connectivity.
- Visualise the overall graph and its degree distribution.
- Identify structurally important bridge edges.
- Detect communities using Greedy Modularity.
- Detect communities using Label Propagation.
- Compare broad and fine-grained community structures.

## Dataset

The dataset contains anonymised pairs of Facebook user identifiers.

Each row represents a friendship connection between two nodes.

The final graph contains:

- 4,039 nodes
- 88,234 edges
- Network density of approximately 0.01082
- Average degree of approximately 43.69
- Average clustering coefficient of approximately 0.6055
- One connected component

## Analysis Performed

### Constructing the Graph

The edge list was loaded into Python and converted into an undirected NetworkX graph.

### Measuring Network Structure

The following measures were calculated:

- Number of nodes
- Number of edges
- Density
- Average degree
- Average clustering coefficient
- Number of connected components

### Exploring Degree Distribution

The degree distribution was analysed to identify the presence of highly connected nodes and the broader pattern of user connectivity.

### Calculating Edge Betweenness Centrality

Edge betweenness centrality was calculated to identify friendship links that act as bridges between different regions of the network.

### Detecting Communities

Two algorithms were compared:

- Greedy Modularity
- Asynchronous Label Propagation

## Key Findings

- The network is globally sparse but locally highly clustered.
- Many nodes have relatively few connections, while a smaller number act as highly connected hubs.
- The edge between nodes 107 and 1684 had the highest observed edge-betweenness centrality.
- Greedy Modularity identified 13 broad communities.
- Label Propagation identified 71 smaller communities.
- The two methods revealed community structure at different levels of granularity.

## Technologies Used

- Python
- pandas
- NumPy
- NetworkX
- Matplotlib
- Jupyter Notebook

## Limitations

- The dataset represents anonymised combined ego networks rather than all Facebook users.
- The full-network visualisation is too dense for interpreting individual edges.
- Exact edge betweenness can be computationally expensive.
- Community-detection results depend on algorithm assumptions.
- Label Propagation may vary because the process is partly stochastic.
- Structural importance does not reveal the social meaning of a relationship.
