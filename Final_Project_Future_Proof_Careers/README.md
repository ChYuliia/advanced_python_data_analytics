# Final Capstone Project: Future-Proof Careers in the Age of AI and Automation (2025–2035)

This capstone project presents an end-to-end U.S. labor market analysis using Python's `pandas`, `seaborn`, and `matplotlib` libraries. Combining official 10-year employment projections from the U.S. Bureau of Labor Statistics (BLS) with standardized workplace task ratings from the O\*NET Database, the study investigates which U.S. occupations are projected to grow while remaining resilient to AI and automation through 2035, and what education credentials are required to enter them. After auditing 305,389 raw O\*NET records and aligning federal SOC taxonomies across 760 clean occupations, the workflow engineers a composite **AI Resilience Index**, screens 55 work-context correlations, and delivers a standardized suite of executive visualizations and policy recommendations.

---

## Technical Stack & Environment

- **Language:** Python 3.9+
- **Libraries:** `pandas`, `seaborn`, `matplotlib`, `textwrap`
- **Environment:** Jupyter Notebook (`.ipynb`) & Exported PDF Research Report
- **Reference Curriculum:** CSC 2267 / Murach's Python for Data Analysis (Sinclair Community College)

---

## Dataset Overview

- **Sources:**
  - **U.S. Bureau of Labor Statistics (BLS)** — *Employment Projections (2025–2035), Table 1.2* (*Public Domain*): 1,117 raw rows (831 detailed line-item occupations) with 10-year employment projections, annual average openings, and typical entry-level education requirements.
  - **O\*NET Database** — *Work Context* (*CC BY 4.0*, U.S. Department of Labor/ETA): 305,389 raw records measuring 57 workplace characteristics across 911 O\*NET-SOC occupations.
- **Datasets:**
  - `data/occupation.xlsx` — Raw BLS Table 1.2 employment projections.
  - `data/Work Context.xlsx` — Raw O\*NET Work Context ratings.
- **Merged Analytical Dataset (`df`):**
  - **760 detailed U.S. occupations** across 22 Major Occupational Groups with **zero missing values** across all target variables.

---

## Analytical Methods & Highlights

1. **Data Quality Audit & Standardization:**
   - Audited all 305,389 O\*NET records to resolve mixed measurement scales (`CXP`, `CX`, `CTP`, `CT`), filtering strictly to `Scale ID == 'CX'` summary mean scores (1–5 scale).
   - Identified and removed **11,491** statistically unreliable estimates (`Recommend Suppress == 'Y'`).
   - Truncated 10-character O\*NET-SOC sub-codes (e.g., `15-2051.00`) to 7-character BLS SOC codes (`15-2051`), averaged sub-occupations via `pivot_table(..., aggfunc='mean')`, and mapped all occupations to their 22 Major Occupational Groups.
   - Standardized a unified project color palette (`#2E86AB` blue for Future-Proof/Growing, `#D64550` red for High-Risk/Declining, `#F18F01` orange for Non-4-Year Degree pathways) via global constants.

2. **Feature Engineering (`AI Resilience Index`):**
   - Synthesized five core O\*NET work-context metrics (1–5 scale) into a single composite index:
     - **Human Advantage:** Mean of *Freedom to Make Decisions*, *Determine Tasks, Priorities and Goals*, and *Contact With Others*.
     - **Automation Risk:** Mean of *Degree of Automation* and *Importance of Repeating Same Tasks*.
     - **AI Resilience Index:** `Human Advantage - Automation Risk` (economy-wide median: **1.45**, range **-0.47** to **3.09**).

3. **Correlation Screening & Segmentation:**
   - Screened all 55 reliable O\*NET metrics against 10-year projected job growth using `.corr()`, confirming that the composite **AI Resilience Index** (`r = 0.29`) outperforms any individual work-context factor (`r = 0.20–0.25`).
   - Segmented the labor market using the economy median (`1.45`) into **Future-Proof Roles** (`139` occupations, growth `>= 5%`, `2,514.4k` annual openings) and **High-Risk Roles** (`89` occupations, growth `<= -5%`).

4. **Executive Data Visualizations (300 DPI):**
   - **Chart 1 (`chart1_correlation.png`):** Condensed diverging Seaborn `heatmap()` (`RdBu`, centered at 0) comparing correlation strengths with 10-year job growth.
   - **Chart 2 (`chart2_relplot.png`):** Quadrant bubble map (`sns.relplot()`) plotting all 22 Major Occupational Groups by Average AI Resilience vs. Median Projected Growth, sized by annual openings.
   - **Chart 3 (`chart3_top10_contrast.png`):** Diverging horizontal bar chart (`sns.catplot()`) contrasting the Top 10 Future-Proof roles against the Top 10 High-Risk roles.
   - **Charts 4A & 4B (`chart4_pie.png`, `chart4_education_bars.png`):** Donut chart and color-coded horizontal bar chart breaking down annual openings by entry-level education credential.
   - **Chart 5 (`chart5_work_context.png`):** Grouped bar chart built on `pd.melt()` long-format data comparing average O\*NET work-context profiles between Future-Proof and High-Risk segments.

5. **Key Strategic Findings:**
   - **Low Resilience Aligns with Job Decline:** The two lowest-resilience sectors—**Office & Administrative Support** (`0.78`) and **Production** (`0.85`)—are also the fastest-declining major groups (**-5.60%** and **-3.55%** median growth, respectively).
   - **Autonomy Protects Jobs More Than Human Contact Alone:** Both Future-Proof and High-Risk roles involve frequent human contact (**4.48** vs. **4.14**). True resilience is driven by **Decision Freedom** (**4.31** vs. **3.67**), **Task Autonomy** (**4.21** vs. **3.68**), and lower **Routine Tasks** (**2.98** vs. **3.68**) and **Automation Degree** (**1.77** vs. **2.45**).
   - **A 4-Year Degree Is Not a Prerequisite:** Across the 139 Future-Proof occupations (**2.51M** annual openings), **49.3%** of all openings (**1.24M/year**) do **not** require a four-year bachelor's degree, highlighting high-demand pathways through associate degrees, postsecondary awards, and hands-on training.

---

## Repository Structure

```text
Final_Project_Future_Proof_Careers/
├── data/
│   ├── occupation.xlsx                        # BLS Employment Projections (2025–2035), Table 1.2
│   └── Work Context.xlsx                      # O*NET Work Context database (305,389 records)
├── docs/
│   ├── Final_Project.pdf                      # Exported notebook PDF
│   ├── Research_Report.pdf                    # Written executive research report
│   └── Future_Proof_Careers_Presentation.pptx # Executive slide deck (if included)
├── images/
│   ├── chart1_correlation.png                 # Correlation screening heatmap
│   ├── chart2_relplot.png                     # 22 Major Occupational Groups quadrant map
│   ├── chart3_top10_contrast.png              # Top 10 Future-Proof vs. High-Risk roles
│   ├── chart4_pie.png                         # Degree vs. non-degree share donut chart
│   ├── chart4_education_bars.png              # Annual openings by detailed education level
│   └── chart5_work_context.png                # Melted O*NET work-context profile comparison
├── notebooks/
│   └── Final_Project.ipynb                    # Executed Jupyter notebook workflow
└── README.md
```
---

### Workflow Summary & Key Learnings

- **Data Quality Auditing & Cleaning:** Audited 305,389 raw O\*NET records to separate incompatible measurement scales (`CXP`, `CX`, `CTP`, `CT`), dropped 11,491 suppressed estimates (`Recommend Suppress == 'Y'`), and isolated 831 detailed BLS `Line item` occupations while extracting 22 Major Occupational Groups from `-0000` summary rows.
- **Cross-Source Taxonomy Alignment:** Truncated 10-character O\*NET-SOC sub-codes (`15-2051.00`) to 7-character BLS SOC codes (`15-2051`), reshaped 55 reliable `CX` metrics via `pivot_table(..., aggfunc='mean')`, and merged both sources into a clean 760-occupation dataset with zero missing values.
- **Composite Feature Engineering:** Constructed the **AI Resilience Index** (`Human Advantage - Automation Risk`) from five standardized O\*NET metrics, validating via `.corr()` across all 55 factors that the composite index (`r = 0.29`) outperforms any individual work-context metric (`r = 0.20–0.25`).
- **Labor Market Segmentation & Reshaping:** Segmented occupations around the economy-wide median resilience (`1.45`) using `.query()`, aggregated annual openings across entry-level education tiers via `.groupby().agg()`, and reshaped work-context profiles into long format with `pd.melt()`.
- **Standardized Executive Visualizations:** Applied global color constants (`#2E86AB`, `#D64550`, `#F18F01`) across five 300-DPI Seaborn/Matplotlib charts—including a diverging correlation heatmap, a 22-sector quadrant bubble map, a Top 10 contrast bar chart, a degree-share donut chart paired with color-coded education bars, and a grouped work-context profile.
- **Executive Synthesis & Policy Takeaways:** Translated statistical findings into actionable recommendations for workers, students, and educators—highlighting that **49.3%** (**1.24M/year**) of openings in Future-Proof roles require no four-year degree and that independent judgment and autonomy, rather than human contact alone, drive long-term resilience.

---

### How to Run

1. Open **Anaconda Prompt** (or your standard terminal/Command Prompt).
2. Navigate to the project directory:
   ```bash
   cd Final_Project_Future_Proof_Careers
   ```
3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
4. In the browser window that opens automatically, navigate to the `notebooks/` folder and open `Final_Project_Yuliia_Chernysheva.ipynb`.
5. Run all cells sequentially (**Kernel → Restart & Run All**) to ingest the BLS and O\*NET datasets (`data/occupation.xlsx` and `data/Work Context.xlsx`), perform the data quality audit, engineer the **AI Resilience Index**, generate all summary tables, and render the five 300-DPI visualizations.

---

### Data Source & Attribution

- **BLS Source:** U.S. Bureau of Labor Statistics (BLS) — *Employment Projections (2025–2035), Table 1.2: Employment by Detailed Occupation* (https://www.bls.gov/emp/). *Public Domain*.
- **O\*NET Source:** National Center for O\*NET Development — *O\*NET Database: Work Context (`Work Context.xlsx`)*, U.S. Department of Labor, Employment and Training Administration (USDOL/ETA) (https://www.onetcenter.org/database.html). Licensed under *CC BY 4.0*.
