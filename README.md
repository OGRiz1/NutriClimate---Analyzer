# NutriClimate-Analyzer
Python (Tkinter) app for exploring and comparing foods by nutrition, estimated greenhouse gas emissions and diet guidance, with lower-emission alternatives.
# NutriClimate: Food Nutrition & Climate Analyzer

A Python desktop app for exploring and comparing foods by nutrition,
estimated greenhouse gas (GHG) emissions and diet guidance.

## Features
- Search and sort 7,675 foods
- View macronutrients and energy per 100 g
- Compare two foods side by side
- Find lower-GHG alternatives in the same food group
- See a simple GHG bar chart

## How to run
1. Install Python 3 with Tkinter.
2. Keep `nutriclimate.py` and `foods.csv` in the same folder.
3. Run `python nutriclimate.py`.

## Concepts used
Variables, lists, loops, conditionals, functions, searching and sorting.
No machine learning.

## Data
- Nutrition: extracted from U2.csv in
  [Food-composition-dataset](https://github.com/ZHYmax/Food-composition-dataset).
  Carbohydrates are estimated as carbohydrate calories divided by 4.
- GHG: approximate category values, matched by the start of the food name.
  Only 1,052 foods have an estimate, and they have not been verified.
- Diet guidance: simplified labels based on WCRF recommendations.

## Limitations
This is a student project for learning purposes, not dietary advice.
Matching by name can misclassify processed foods.
