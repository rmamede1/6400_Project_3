# Report

Project 3 for IE6400-Foundations Data Analytics (MSc in Data Analytics Engineering, Northeastern University Vancouver).

**Author:** Rodrigo Mamede

## Overview

This project analyzes the keywords of articles to find which topics are connected. Two keywords are connected when they appear together in the same article. The result is a weighted keyword network

## The dataset

After removing the column title, the dataset has 66 rows, considering empty rows.
Each row represents one document, and most of them have between ten and twelve keywords.
The keywords are in a cell, which means that some keyword are just a single word while others have two ore more keywords.
To clean the data, it was removed the column title and the words were converted to lowercase.

## The network
The co-occurence matrix is symmetric having 248 unique keywords as bothe columns and rows (248 x 248), also it has 2,141 connections.
Although this seems like a lot of connections, the scatter plot shows (see "The scatter plot" section) that the connexions are sparse.

The weight is 2,439, just 298 above the 2,141 connections. This means that most of the edges have weight 1 and appear together in only one article.

## Degree and strenght
Strenght is always equal or greater than degree, and the results show that most of the keywords have strength equal degree.
In other words, most of the keywords appear in only one article.

The top 10 keywords by degree and by strength are the same having **organizational behavior** as the most connected keyword in both rankings.


## The scatter plot
The scatter plot show the relationship between `degree` (x-axis) and `strength` (y-axis).
Moving right further from zero in x-axis means a higher degree, moving up further from zero in y-axis means higher strength.

The chart shows that most of the keywords are concentrated around thirty for degree and strength (bottom-left corner), which means that most of the keywords appear one or two in the articles.
In the middle the dots become sparse, showing the few keywords that have more connections
Since **organizational behavior** has the highest values for degree and strength, it is easily seen in the left top corner.