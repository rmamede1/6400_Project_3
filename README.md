# Exploring Keyword Co-occurrence Networks

Project 3 for IE6400-Foundations Data Analytics (MSc in Data Analytics Engineering, Northeastern University Vancouver).

**Author:** Rodrigo Mamede

## Requirements

- import pandas as pd
- import nltk
- nltk.download('punkt')
- nltk.download('stopwords')
- from nltk.corpus import stopwords
- from nltk.tokenize import word_tokenize
- import networkx as nx
- import matplotlib.pyplot as plt
- import seaborn as sns


## Overview

This project analyzes the keywords of articles to find which topics are connected. Two keywords are connected when they appear together in the same article. The result is a weighted keyword network

## Repository contents

| File | Description |
|------|-------------|
| `RodrigoMamede.Project 3.ipynb` | Jupyter notebook with all tasks and code |
| `keywords_data.csv` | Dataset: each row is an article, with its title and keywords (Keyword 1, Keyword 2, ...) It is inside the folder `data`| 
| `README.md` | This file |
| `report.md` | Report of the Project 3 |

## Tasks

1. **Load the data:** read the CSV into a pandas DataFrame and display the first rows.
2. **Extract the keywords:** drop the `Title` column, replace empty cells with `""`, and convert the DataFrame into a list of keyword lists (one list per article). Keywords are converted to lowercase and kept whole, so multi-word keywords like "organizational sociology" remain a single node.
3. **Find co-occurrence pairs:** for each article, pair every keyword with every other keyword in the same article.
4. **Build the co-occurrence matrix:** a symmetric table where rows and columns are the unique keywords and each cell counts the articles where the two keywords appear together.
5. **Weight the pairs:** sort each pair alphabetically before counting with `nltk.FreqDist`, so that ('a', 'cat') and ('cat', 'a') count as the same pair. Co-occurrence is treated as undirected, as required.
6. **Create the network:** build an undirected weighted graph with NetworkX and report the number of nodes and edges.
7. **Calculate metrics for each keyword:**
   - **Degree:** number of unique keywords it connects to
   - **Strength:** sum of the weights of all its connections
8. **Rank the results:** top 10 keywords by degree, top 10 by strength, and top 10 keyword pairs by weight.
9. **Visualize:** scatter plot of degree (x-axis) vs strength (y-axis).


## How to run

1. Clone this repository.
2. Make sure `Keywords_data.csv` is in the location the notebook reads it from.
3. Open `RodrigoMamede.Project 3.ipynb` in Jupyter and run all cells from top to bottom.
