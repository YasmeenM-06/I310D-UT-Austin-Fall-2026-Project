## I310D-UT-Austin-Fall-2026-Final-Project

Final project for I 310D: Introduction to Human-Centered Data Science

**Professor:** Dr. Abhijit Mishra

## Group Members

- Arya Adhikary
- Marissa Flores
- Yasmeen Mazuca
- Keondre Reese

## Project Overview

We investigated follower growth among highly followed Instagram accounts (Top-50) over a 4-week period, September 25th - October 23, 2026.

Our research question was:

**Can an account's country, category, and starting rank help predict whether an account will gain or lose followers during a period of time?**

We also compared average percentage follower growth between Music and Sports accounts.

## Repository Files

- I310D_Project_Instagram_Follower_Growth.ipynb: Final notebook containing all the code, comments, graphs, model evaluation, analysis, statistical test, and LIME explanation.
- daily.csv: Instagram account data used for the analysis. Sourced from Kaggle by Arkhip Lisitsa and comes from FastSocial Top Charts.
- ALL: Initial text copy of the analysis code.
- I 310D Instagram Follower Growth Project Report.pdf: Final project report
- README.md: Project overview and instructions.

## How to Run the Notebook

1. Download Instagram_Follower_Growth.ipynb and daily.csv from this repository.
2. Open Googe Colab (https://colab.research.google.com/)
3.  Use File → Upload notebook to open the downloaded notebook.
4. Upload daily.csv to the Colab runtime using the Files panel. DO NOT CHANGE THE FILE NAME.
5. Install the required libraries before running the analysis. If libraries are not being downloaded, add a code cell at the top with this:
   
"%pip install pandas numpy matplotlib scipy scikit-learn lime ipython"

6. Run the notebook cells from top to bottom (or just click "Run all").

If the notebook includes an upload prompt, select daily.csv when prompted. Temporary data files may need to be uploaded again after the Colab runtime resets.

## Final Report

[Read our final project report](I 310D Instagram Follower Growth Project Report.pdf)
