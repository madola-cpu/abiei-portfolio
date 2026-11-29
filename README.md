# Data Science Portfolio

#### Technical Skills:
        Python, pandas, NumPy, Matplotlib, seaborn, SciPy, scikit-learn, Google Colab
        Advanced Excel, SQL Tableau

## Education
B.A., Economics-Mathematics | Whitman College

## Projects
### Mini-Project 1: Collecting & Analyzing Phone Sensor Data

Used a phone's accelerometer (Physics Toolbox app) to estimate a group member's height by dropping the phone from forehead level and recording z-axis acceleration. In Python, I calibrated the signal against the stationary readings, then numerically integrated acceleration twice with `cumsum` to get velocity and position. The estimate came out to 1.707 m against an actual height of about 1.73 m (5'7"). I wrapped the steps in a reusable function and ran it on each group member's recording. In a second experiment, I used the phone's magnetometer to see how rotating the phone changes the measured magnetic field. The components shifted direction with each rotation, as expected, but the total magnitude also varied (from 42.1 to 50.1), which points to nearby objects, small changes in position, or sensor calibration effects.

![Phone Drop Acceleration](assets/phone_drop_acceleration.png)

### Mini-Project 2: Analyzing Personal Data

Analyzed 10,000 timestamps from my exported Spotify streaming history (October 2025 to April 2026) to find time-based patterns in my listening habits using pandas and Matplotlib. On average, a listening event ended about every 30 minutes. My busiest day was February 17, 2026, with 187 events, and February 2026 was my most active month (1,888 events). Most listening happened between 4 PM and 10 PM UTC. I then merged my daily listening counts with NOAA daily weather data to ask whether weather affects how much I listen. Correlations with precipitation (0.065), maximum temperature (-0.029), and minimum temperature (-0.112) were all very weak, so weather had little relationship with my listening activity.

![Daily Spotify Listening Activity](assets/spotify_daily_listening.png)

### Mini-Project 3: Cluster Analysis & Visualization on U.S. Cities Parks & Recreation Data

Applied hierarchical and k-means clustering in Python (SciPy, scikit-learn) to 2024 parks and recreation data for 100 U.S. cities. I normalized the features first. Hierarchical clustering (Ward linkage) on parks per 10,000 residents and investment dollars separated cities into low-investment, moderate-investment, and outlier groups, with Irvine, CA alone in its own cluster (1,067 investment dollars and 10.5 parks per 10,000 residents). K-means on population and acres per 1,000 people singled out Anchorage, AK (3,022 acres per 1,000 people) and New York, NY (8.7 million residents). A final k-means model on all numeric features, with k = 15 chosen by the elbow method, grouped cities by their recreation facilities, parkland, population, and investment. I compared those groups with a heatmap of each cluster's average feature values.

![Parks Hierarchical Clusters](assets/parks_hierarchical_clusters.png)

### Mini-Project 4: Exploring APIs *(in progress)*

Pulled live data from public APIs with Python (`requests`, pandas). In Part 1, I queried NASA's Near Earth Object API for asteroids making close approaches to Earth during my next birthday week (August 1–7, 2027). The largest was 414746 (2010 EH20), at about 1,592 m across. The closest was 137108 (1999 AN10), which will pass about 389,855 km from Earth on August 7, 2027, just beyond the Moon's average distance. Using the NEO Lookup endpoint, I found that this pass will be about 58% closer than its closest recorded past approach (935,115 km in 1946).

In Part 2, I'm using the World Bank API to compare South Sudan's economic development since independence in 2011 with five other East African countries: Kenya, Uganda, Rwanda, Ethiopia, and Tanzania. I've collected data from three endpoints (economic observations, country information, and indicator metadata) covering GDP growth, GDP per capita, inflation, unemployment, electricity access, and agriculture's share of GDP. Next, I'll clean and merge the data, analyze missing values, and visualize the results to answer these questions:
- How has South Sudan's economic performance compared with other East African countries since 2011?
- What is the relationship between inflation and economic growth across these countries?
- Has economic growth come with better living standards, measured by GDP per capita and electricity access?
- How does data availability for South Sudan compare with its neighbors, and how does that limit the analysis?

### Final Project: Stock Price Time Series Analysis *(in progress)*

For my CS-215 final project, I'm analyzing the historical performance of a mix of ETFs and individual stocks from my watchlist, using price data from Yahoo Finance. Yahoo Finance is free, easy to access, and covers both ETFs and individual stocks, though some data may be missing or inaccurate, and past prices don't guarantee future performance. The project focuses on three questions:
- How have the ETFs and stocks on my watchlist performed over the past five years?
- Which have had the highest returns and the most price volatility?
- Can historical prices and trends be used to forecast short-term future prices?




