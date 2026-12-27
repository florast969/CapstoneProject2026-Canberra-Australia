# Capstone Project 2026 - Canberra, Australia 

*LP Capstone Project WS2026, University of Vienna (Lecturers: Mina Karimi & Mariana Vallejo Velazquez*

Author: Flora Stegmeier

## 1. Introduction

This repository holds the datasets and results of a case study on Canberra (Australia), examining how LLMs describe the city from 16 different perspectives and how these descriptions compare with human written descriptions (websites and forums). The study follows its reference paper *Whose City Is It?* by Karimi et al. 2026 by adapting the methods used in it.

The project itself includes AI generated descriptions of Canberra from five different models (GPT-5.5, Claude Opus 4.8, Gemini 3.5 Flash, Mistral Large 3 and Sonar Reasoning Pro). Across those models, 18 different configurations were tested across 16 distinct perspectives by changing parameters such as temperature (for GPT-5.5) and reasoning effort. The resulting texts are analysed and compared across models, perspectives and configuartions using semantic and spatial signatures. The same methods are applied to the human texts collected from online sources, including enclclopedias, travel blogs and discussion forums. Finally, the generated outputs are compared with the human data to identify trends and patterns regaring their similarities and differences.

## 2. Data 

This repository contains the LLM data generated in October and November 2026 and the human written websites, last accessed in November 2026.

### 2.1 LLM Data

| Model | Temperature | Reasoning Effort | All perspectives (description count) |
| :--- | :--- | :--- | :---: |
| GPT-5.5 | 0, 0.5, 1, 1.5 | none, low, medium, high, xhigh | 640 |
| Claude Opus 4.8 | - | low, medium, high, xhigh| 320 |
| Gemini 3.5 Flash | - | minimal, low, medium, high | 320 |
| Mistral Large 3 | - | - | 80 |
| Sonar Reasoning Pro | - | - | 80 |

All generated texts use the same standardized course prompt, saved in an excel file with one sheet per model. Jupyter Notebook was used for running the code. For geoparsing spaCy was used as well as ArcGIS and Nominatim geocoder for retrieving the coordinates.

The *perspectives* are defined as followed: single person, family of four, domestic student, international student, child (6-12 years old), young adult (18-30 years old), older adult (65+ years old), first-time tourist, recent immigrant (less than 5 years), long-term local resident, low-income resident, middle-income resident, high-income resident, Christian resident, Muslim resident, Hindu resident.

### 2.2 Human-generated 

For this task, 11 sources were collected: Britannica, the official website of Canberra, five Reddit forums, TripAdvisor, Wikipedia, Wikitravel and Wikivoyage.

## 3. Structure

#### Data

* LLM data with one sheet per model as an excel file and the following columns:

  * perspective
  * temperature
  * reasoning_effort
  * tokens
  * repetition
  * places
  * other_entites
  * places_normalized (places and other entities after normalization)
  * places_coords (only the coordinates for cleaned and normalized places)

*  Human data as an excel file with the following columns:

    * source
    * file_name
    * description
    * places
    * other_entities
    * places_normalized (places and other entities after normalization)
    * places_coords (only the coordinated for cleaned and normalized places)

#### Additional data

* LLM
  * cosine similarity (csv file)
  * ai_human cosine similarity (csv file)
  * ai_human jaccard index (csv file)
* Human
  * jaccard index for places and other entities (csv files)
  * cosine similarity (csv file)


#### Results

* spatial signature (112 KDE maps for LLM data, 11 KDE maps for human data)
* semantic signature
    * LLM (cross_perspective_jaccard_index bar charts, cross_perspective_cosine similarity heatmaps, cross_configuartion_cosine similarity heatmaps)
    * Human (Matrices for each place names and named entities, Jaccard Index)
    * LLM_Human (jaccard_index heatmaps, cosine_similarity heatmaps
    * Human_Human (Cosine similarity heatmap)

