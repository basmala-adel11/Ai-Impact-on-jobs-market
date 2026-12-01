# AI Impact on Jobs & Workforce — DEPI Graduation Project

## 1. Project Overview
An interactive Business Intelligence solution built in **Microsoft Power BI** to analyze the impact of Artificial Intelligence across 30,000 global workforce records (2024–2026), evaluating automation vulnerability, reskilling efficiency, and financial ROI.

## 2. System Requirements
* **Software:** Microsoft Power BI Desktop (Latest Version) or Power BI Service account.
* **Operating System:** Windows 10 / Windows 11 (64-bit).
* **Hardware:** Minimum 8 GB RAM recommended for smooth DAX query execution across the 30,000-row Star Schema model.

## 3. Installation & Configuration Instructions
1. Clone or download this repository to your local machine.
2. Ensure both `AI_Jobs_Project_final_dax.pbix` and the dataset file are stored locally.
3. Open `AI_Jobs_Project_final_dax.pbix` using **Power BI Desktop**.
4. *(Optional)* If refreshing the data source, go to **Transform Data -> Data Source Settings**, update the file path to point to your local dataset file, and click **Refresh**.

## 4. Execution & Usage Guide
* Use the top navigation buttons to switch between the 4 analytical views:
  1. **Market Overview:** Macro workforce impact, YoY growth, and layoff-to-transformation ratios.
  2. **Job & Skills Analysis:** Role vulnerability, reskilling duration, and decomposition tree root-cause analysis.
  3. **AI Technologies:** Adoption breakdown across LLMs, Copilots, Computer Vision, and ML.
  4. **Cost & Investment:** Total AI spend, reskilling vs. displacement cost comparison, and productivity ROI.
* Apply the global slicers (`Job Category`, `Region`, `Year`) on the right panel to filter metrics dynamically.
