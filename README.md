Kolkata Weather Analysis, 2000-2025

Is Kolkata getting hotter or wetter? I analysed 26 years of daily weather to find out.

Data
Daily weather for Kolkata from the Open-Meteo historical archive, 1 Jan 2000 to 31 Dec 2025 (9,497 days, no missing values). This is modelled data for the area, not readings from a single weather station.

Tools
Python (pandas, matplotlib), SQL (SQLite), Excel (pivot table and dashboard), Google Colab.

Questions I answered
1. How has the yearly average temperature changed?
2. What does a typical year look like, month by month?
3. How many very hot days (above 38°C) happen each year?
4. How has monsoon (June-September) rainfall changed?
5. How many heavy-rain days (above 50 mm) happen each year?
6. Which years stand out?

Findings
- Yearly average temperature: highest in 2010, lowest in 2001. The last 13 years were only 0.08°C warmer than the first 13, while hottest and coolest years differ by 1.25°C. No clear long-term trend.
- Hot days (above 38°C): 426 in 2000-2012 and 427 in 2013-2025. Most in 2010 (67), fewest in 2018 (10).
- Monsoon rainfall: wettest 2011 (1,625 mm), driest 2010 (877 mm). The last 13 years averaged about 168 mm more, but the swing between years is 748 mm, so it is only a weak hint.
- Heavy-rain days (above 50 mm): only 16 in 26 years, most in 2017 (3).
- Hottest month is May, wettest is July.
- Overall: year-to-year variation is larger than any change over time.

How I checked my work
- I tried different thresholds (36, 38 and 40°C; 30, 50 and 80 mm) to see if the conclusions held.
- I repeated two analyses in SQL and the results matched pandas.
- I checked extreme values against dates (e.g. 155 mm of rain on 17 June 2011).

Limits
26 years at one location cannot settle a climate question. The data is modelled, so it can differ from station readings.

Files
- `kolkata_weather_analysis.ipynb`: full analysis notebook
- `Kolkata_Weather_Dashboard.xlsx`: Excel dashboard
- `kolkata_charts.png`: summary charts

About how this was built
I used an AI assistant as a tutor for code and explanations. I ran every step, checked the outputs, corrected mistakes in the AI's claims, and wrote my own conclusions.

Contact:

Swarnava Bhattacharya Email: swarnavabhattacharya443@gmail.com Phone: +91-8420449287 LinkedIn: www.linkedin.com/in/swarnava-bhattacharya
