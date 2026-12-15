# Data-Analysis-Assignment


| Person | Role                          |
| ------ | ----------------------------- |
| 1      | Cleaning                      |
| 2      | Data model and DAX            |
| 3      | Dashboard and answers Q1–Q5   |
| 4      | Forecast and insights         |
| 5      | Regression and final assembly |

---

## Person 1: Data cleaning (Power Query)
**Receives:** the raw Excel file and the template.

**Does:**
1. Loads the Data sheet into Power BI Desktop and does all cleaning as Power Query steps with clear step names.
2. Confirms that Parts Cost + Labor Cost = Total Invoice after cleaning, and records the clean row count.
3. Adds the transformation columns the team will need:
    - Governorate and District, split from Service Center.
    - Car Age band.
    - Month and Year, if not handled by a Date table.
4. Fills in the **Cleaning_Log** sheet

**Report sections:** 1 Cover, 2 The business, 3 The data (rows and columns before and after, period, key columns), 4 Data cleaning.

**Hands off:** `DS01_Dashboard_v1` (the .pbix with clean Power Query steps), the filled Team_Info and Cleaning_Log, and a note listing the clean row count and the decisions on missing and extreme values.

---
## Person 2: Data model and DAX
**Receives:** Person 1's .pbix.

**Does:**
1. Splits the clean flat table into a star schema:
    - One fact table at job-card level.
    - At least two dimensions. Natural options are Dim_Center (Center ID, name, governorate, district), Dim_Technician (Technician ID, Level) and Dim_Service (Service Code, Service, Category).
    - Decide how to handle Car Brand, which has no ID.
2. Makes sure every dimension has exactly one row per key.
3. Builds a **Date table** (Power Query or DAX) and marks it as a date table.
4. Creates **one-to-many relationships** from each dimension to the fact table.
5. Fills the **Model_Tables** sheet: table name, type (dropdown), key, grain, row count, related table.column, and the 1:* relationship.
6. Writes **at least 6 DAX measures**, including **at least 2 time-intelligence** ones.
7. Fills the **DAX_Measures** sheet: name, DAX code, meaning, whole-dataset value, and time intelligence Yes or No. Copy the DAX exactly from Power BI.
8. Checks that measure totals match the clean data.

**Report sections:** 5 Data model (Model view screenshot plus a table of each table, key, grain and relationships), 6 Measures (table of name, DAX and meaning).

**Hands off:** `DS01_Dashboard_v2` (model and measures), the filled Model_Tables and DAX_Measures sheets, and a list of the measures with what each one means.

---
## Person 3: Power BI dashboard and answers Q1-Q5
**Receives:** Person 2's .pbix.

**Does:**
1. Builds a report with **at least 2 pages**: an executive overview and a detailed analysis page.
2. Adds **4 to 6 KPI cards**.
3. Builds **at least 6 visuals**, each with a title and a fitting type.
4. Adds **slicers**, including a date slicer, that filter the page.
5. Adds at least one **drill-down or drill-through**, for example Category:Service, or a drill-through to technician detail.
6. Applies a clean, consistent design: colours, fonts, alignment and titles.
7. Exports every page to **`DS01_Dashboard.pdf`** (File > Export > PDF).
8. Records the number behind each answer, so the report can quote it.

**Report sections:** 7 Dashboard (screenshot of each page and a short usage guide), 8 Answers for **Q1-Q5** (one sub-heading each, with numbers and the visual). Leave the Q6 and Q7 sub-headings in place for Persons 4 and 5.

**Hands off:** `DS01_Dashboard.pbix` (final), `DS01_Dashboard.pdf`, and a list of key findings with their numbers.

---
## Person 4: Forecast and insights
**Receives:** the final .pbix, plus the findings list from Person 3.

**Does:**
1. Gets the **monthly Total Invoice** series, about 36 months (Oct 2023 – Sep 2026). Take it from the model and check that the sum matches the total from Person 2's measure.
2. Builds the **Forecast** sheet in the template's layout:
    - Month and Actual columns.
    - Holdout flag: the last 6 months are Yes.
    - **At least 2 methods** (for example moving average, exponential smoothing, trend, FORECAST.ETS). Forecast the 6 held-out months with each.
    - Absolute error and absolute % error columns.
    - **MAE and MAPE** for each method.
    - The chosen method, with a reason.
    - The forecast for the **next 6 months**.
3. Keeps everything as **formulas**. Typed-in numbers lose marks.
4. Makes a chart of the actuals, the holdout forecast and the future forecast.
5. Looks across the dashboard findings and the forecast, then writes **at least 3 extra insights** and **at least 3 actions**, each action tied to a specific finding.

**Report sections:** 9 Forecast (methods, MAE/MAPE table, chosen method, 6-month forecast with chart), the **Q6** sub-heading in section 8, and 11 Insights and recommendations.

**Hands off:** the filled Forecast sheet, a chart image, and the insights and actions.

---

## Person 5: Regression and final assembly
**Receives:** the clean data (Person 1's output) and everyone's files and sections.

**Does:**
1. Builds the regression data in the **Regression** sheet from column A. Target is **Labor Hours**. Suggested predictors: Service (or Category), Technician Level, Car Age, and possibly Car Brand.
    - Convert categorical variables to **0/1 dummies**, leaving out one reference category per variable. Use formulas where possible.
    - **Don't** use Labor Cost, Parts Cost or Total Invoice as predictors. They are computed from the hours, which makes the model circular.
    - Apply the cleaning decisions on missing and extreme hours consistently.
2. Runs the **ToolPak regression** and pastes the output at **M4**.
3. Interprets the coefficients, R² and p-values, and says which variables matter and why.
4. Makes **one prediction**, with the inputs and result written below the output **using a formula**.
5. **Assembles the final report:**
    - Merges everyone's sections into `DS01_Report.pdf`: max 12 pages plus appendices, in English, with the 13 required headings in order.
    - Writes the **AI use statement** from everyone's notes, listing every tool, what was asked, and what was changed. Writing "none" when AI was used is treated as copying.
    - Writes the **contribution table** with each member's name, ID and parts.
6. **Final check:**
    - File names are exactly `DS01_Dashboard.pbix`, `DS01_Dashboard.pdf`, `DS01_Models.xlsx` and `DS01_Report.pdf`.
    - All 6 template sheets are filled and none was renamed or reordered.
    - Report numbers match the dashboard and Excel.
    - The representative uploads the four files.

**Report sections:** 10 Regression (model, coefficient table, R², key variables, worked prediction), the **Q7** sub-heading in section 8, 12 AI use statement, 13 Contribution table.

**Hands off:** the final four files, uploaded by the team representative.
