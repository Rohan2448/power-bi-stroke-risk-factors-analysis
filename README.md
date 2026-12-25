# Analysis of Risk Factors for Stroke (CDC Survey 2020)

An interactive Power BI report that explores how stroke prevalence varies by age, diabetes status, BMI, ethnic group and existing health conditions, using the CDC's 2020 health survey of US adults.

**[View the live report](https://app.powerbi.com/view?r=eyJrIjoiYjA2NjZmZTItNTdlNS00MjJhLTg1YjAtODBlZmJmZGIyNjlmIiwidCI6IjkxMWFiMzZiLWVjMGUtNGM5Ny04ZjJlLWVlNWY5NTQ3MzRmMiJ9)**

> [!TIP]
> **▶️ Play the video for a quick tour of the report**

https://github.com/user-attachments/assets/9220636d-78b7-4b43-8105-a8461d890a19

## Project overview
Stroke is one of the leading causes of death and long-term disability. This project analyses survey responses from 319,795 US adults to understand which groups report the highest stroke prevalence. It answers questions such as:

- How does stroke prevalence change with age?
- How does diabetes status relate to stroke prevalence?
- Is stroke more common at higher BMI levels?
- How does stroke prevalence differ across ethnic groups?
- Which combinations of age, gender, heart disease and kidney disease show the highest stroke prevalence?

## Key insights derived
- **Overall:** 12,069 of 319,795 respondents (3.8%) reported having had a stroke.
- **Age:** Stroke prevalence rises steadily with age, from 0.3% at ages 18–24 to 9.5% at 80 or older, about 30 times higher.
- **Diabetes:** Respondents with diabetes have a stroke prevalence of 9.2%, about three times that of respondents without diabetes (2.9%).
- **Ethnic group:** Prevalence is highest among American Indian/Alaskan Native respondents (5.9%) and lowest among Asian respondents (1.9%).
- **Associations, not causes:** The data is self-reported survey data, so these findings show associations, not proof that a factor causes stroke.

## Report page

![Report](Images/report_screenshot_stroke_summary.png)

## Dataset
[Personal Key Indicators of Heart Disease](https://www.kaggle.com/datasets/kamilpytlak/personal-key-indicators-of-heart-disease), from Kaggle, based on the CDC's 2020 Behavioral Risk Factor Surveillance System (BRFSS) survey. One flat file with one row per respondent.

The flat file was transformed in Power Query, and appropriate dimension tables were created, including a junk dimension for the Yes/No health flags.

## Data model
The data was reshaped into a star schema. The fact table has one row per respondent.

- `fact_respondents`
- `dim_age_category`
- `dim_gender`
- `dim_ethnic_group`
- `dim_diabetic`
- `dim_gen_health`
- `dim_health_flags` (junk dimension for the Yes/No flags: heart disease, kidney disease, smoking, alcohol drinking, physical activity, difficulty walking, asthma and skin cancer)

All relationships are one-to-many with single-direction filtering.

**Semantic model**

![Semantic model](Images/semantic_model_screenshot_stroke.png)

## DAX measures
**People Surveyed:** Counts the distinct respondents, based on the current filters.
```dax
People Surveyed =
DISTINCTCOUNT ( fact_respondents[respondent_id] )
```

**People That Had Stroke:** Counts the respondents who reported having had a stroke, based on the current filters.
```dax
People That Had Stroke =
CALCULATE (
    [People Surveyed],
    fact_respondents[stroke] = "Yes"
)
```

**% Of People That Had Stroke:** The share of respondents who reported having had a stroke (stroke prevalence), based on the current filters.
```dax
% Of People That Had Stroke =
DIVIDE ( [People That Had Stroke], [People Surveyed] )
```

## Report features
- KPIs: number of people surveyed, stroke cases and stroke prevalence %
- Stroke prevalence by age group, diabetes status, BMI range and ethnic group
- Stroke prevalence by risk profile: a table combining age group, gender, heart disease and kidney disease
- Slicers for heart disease, kidney disease and gender, plus a reset button

## Tools
Power BI Desktop · Power Query · DAX · Power BI Service

---
Created by Rohan Arabatti
