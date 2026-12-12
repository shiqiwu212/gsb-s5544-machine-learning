# Finding restaurant markets for Moodtive

GSB 5544 Machine Learning · Fall 2026 · Shiqi Wu

I compared estimates of restaurant locations across 3,022 U.S. counties and county equivalents in 2023. I tested whether counts of businesses in other industries improved estimates based on population and median household income. The results help me decide where to research potential customers for Moodtive.

## Project files

- [Executive summary](Final_Project_Executive_Summary_Shiqi_Wu.html) — Download the HTML file and open it in a browser to see the full report and figures.
- [Details notebook](Final_Project_Details_Shiqi_Wu.ipynb) — Data preparation, model tuning, evaluation and error analysis.
- [Executive summary notebook](Final_Project_Executive_Summary_Shiqi_Wu.ipynb) — Source for the report.
- [Presentation slides](Final_Project_Presentation_Shiqi_Wu.pptx) — Main results and recommendations.
- [YouTube presentation link](Final_Project_YouTube_Presentation_Link_Shiqi_Wu.pdf) — Open the PDF and click the link to watch the 9-minute, 30-second presentation. If the preview does not open the link, download the PDF or copy the URL into your browser.

## Reproducing the analysis

Keep both notebooks in the same directory. Run the details notebook from top to bottom in a Python Jupyter environment with internet access. The executive summary notebook runs the details notebook at the start, so it needs the same environment and data access.

The analysis reads public U.S. Census Bureau data from [County Business Patterns](https://www.census.gov/data/datasets/2023/econ/cbp/2023-cbp.html), the [American Community Survey](https://www.census.gov/programs-surveys/acs/data/summary-file/2023.html) and the [Gazetteer Files](https://www.census.gov/geographies/reference-files/time-series/geo/gazetteer-files.2023.html).
