# EDA Flight Price Data

This project is an Exploratory Data Analysis (EDA) and Feature Engineering (FE) notebook for flight ticket price data.

## Dataset

The analysis uses the flight_price.xlsx file included in this repository.

This dataset contains 10,683 flight records with columns such as:
- Airline
- Date_of_Journey
- Source
- Destination
- Route
- Dep_Time
- Arrival_Time
- Duration
- Total_Stops
- Additional_Info
- Price

Based on the file structure, columns, and values, this dataset appears to match the Kaggle Flight Price Dataset:
[Flight_price_dataset](https://www.kaggle.com/datasets/sakshiidewangan/flight-price-dataset)

## What Happens In This Notebook

In the notebook, the dataset is first loaded from Excel and explored using:
- sample rows
- shape check
- info()
- describe()

Then feature engineering and preprocessing steps are done:
- Date_of_Journey is split into Date, Month, and Year
- Arrival_Time is cleaned and split into Arrival_hour and Arrival_min
- Dep_Time is split into Dept_hour and Dept_min
- Total_Stops is converted from text labels to numeric values
- columns like Date_of_Journey, Arrival_Time, Dep_Time, and Route are dropped after extracting useful information
- categorical columns such as Airline, Source, and Destination are prepared for encoding
- OneHotEncoder is used to transform selected categorical features

## Purpose

The main purpose of this project is to understand the factors that affect flight ticket prices and to convert the raw booking data into cleaner features for prediction work.

This EDA helps answer questions like:
- how airline choice affects price
- how source and destination influence fares
- how departure time, arrival time, and travel duration can be converted into useful model features
- how number of stops relates to price

## Files

- 7. EDA and FE Flight price prediction.ipynb : notebook with EDA and feature engineering
- flight_price.xlsx : dataset used in the notebook
