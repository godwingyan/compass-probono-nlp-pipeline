# Compass Pro Bono — NLP Survey Analysis Pipeline

## Project Overview
An end-to-end NLP data engineering pipeline built to analyze 
open-ended survey responses from Compass Pro Bono clients and volunteers they worked over the past year. 

The pipeline classifies comments into themes, detects sentiment (positive,nuetral,negative,mixed), 
and outputs an interactive Power BI dashboard for business insights.

## Tech Stack
- **Python** (Pandas, NumPy, boto3)
- **Amazon Comprehend** (Custom NLP Classification)
- **Amazon S3** (Training data storage)
- **Power BI** (Dashboard and visualization)
- **Jupyter Notebook** (Pipeline documentation)

## NLP Pipeline Architecture
Raw Clients/Volunteer Data (Excel/SurveyMonkey)
↓

Data Cleaning & Preprocessing:
- Rename 50+ columns
- Convert N/A strings to NaN
- Recode Likert text responses to numeric (1-5)

↓
Likert Analysis & Outlier Detection:
- Composite scores per cluster (CompassExp, Project, Volunteer, Recommend)
- Flag respondents with inconsistent ratings (Positive Range)
↓

AWS Comprehend Custom Classification:
- 7 custom models trained (one per comment column)
- Labeled training CSVs built and uploaded to Amazon S3
- Single-label classification mode
- Real-time endpoint classification via boto3
- Retry logic for HTTP 429 throttling errors
↓

Theme Classification Output:
- Each comment assigned to one theme per column
- Results saved as classified CSVs

↓
Sentiment Scoring:
- AWS Comprehend detect_sentiment (no training needed)
- Returns POSITIVE, NEGATIVE, NEUTRAL, MIXED + confidence score
- Applied across all 400+ comments

Analytical Outputs:
- Theme Frequency Analysis (comment count per theme per column)
- Likert vs Theme Correlation (avg satisfaction score per theme)

↓

Master Thematic Matrix (Long Format):
- All 7 columns combined into one unified table
- Each row = one comment with theme, sentiment, Likert score

↓

Power BI Dashboard (4 pages):
- Exported 4 analytical CSVs for business visualization





## Key Results
- **400+** survey comments classified into themes
- **8** custom AWS Comprehend models trained
- **65.25%** of responses detected as POSITIVE sentiment
- **1** respondent flagged as outlier across Likert clusters
- **4-page** interactive Power BI dashboard built

## Dashboard Pages
| Page | Content |
|------|---------|
| Page 1 | Theme Overview — Theme frequency by column question |
| Page 2 | Sentiment & Outliers — donut chart + KPI cards | 
| Page 3 | Master Table — filterable by sentiment/theme/column |
| Page 4 | Likert Correlation — avg satisfaction score by theme |

## Pipeline Sections
| Section | Description |
|---------|-------------|
| 1.1 | Import libraries and set working directory |
| 1.2 | Load original Excel survey data |
| 1.3 | Data cleaning — rename columns, recode Likert comments into values |
| 1.4 | Outlier detection — composite scores per cluster |
| 1.5 | AWS Comprehend classification (boto3) |
| 1.6 | Sentiment scoring — detect_sentiment API |
| 1.7 | Theme frequency analysis | 
| 1.8 | Likert vs theme correlation |
| 1.9 | Master thematic matrix (long format) |

## AWS Comprehend Models
| Column | Themes |
|--------|--------|
| WayExpBeBetter | NONE, TIMELINE, TEAM_STRUCTURE, OTHER |
| Most_Valuable_Part | COLLABORATION, TOOLS/DELIVERABLES, EXPERTISE |
| FeedbackOnExp | GRATITUDE, SUGGESTIONS |
| VolunteersKnownBeforeWork | IDEAS, NONE |
| Project_Outputs | OVERALL_TEAM, TEAMRECOMENDATIONS, OTHER_POSITIVES, FURTHEREVALUATION |
| Volunteer_Feedback_Members | SHOUTOUTS, TEAMWASGREAT, NEGATIVE_SENTIMENT |
| Recommend_Any_Volunteers | ALL_OF_THEM, SPECIFIC_PERSON, NOT_RIGHTNOW |

## How to Reproduce
1. Install dependencies: `pip install pandas boto3 openpyxl numpy`
2. Replace `YOUR_AWS_ACCESS_KEY` and `YOUR_AWS_SECRET_KEY` in Section 4
3. Upload training CSVs to S3 bucket: `compass-nlp-training`
4. Train custom classifiers in Amazon Comprehend console
5. Create endpoints and run Section 4 with `RUN_CLASSIFICATION = True`
6. Run all remaining cells in order
7. Import output CSVs into Power BI

## Important Notes
- AWS credentials are not included for security reasons
- Set `RUN_CLASSIFICATION = True` only if endpoints are active
- Estimated classification runtime: ~6 hours (1 IU endpoint, 7 columns)
- All classified results are pre-saved as CSVs


## Author
Godwin Gyan
Data Intern — Compass Pro Bono (Organization)
FY2026
