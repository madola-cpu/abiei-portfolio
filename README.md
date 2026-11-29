# Data Science Portfolio

#### Technical Skills: Python, pandas, NumPy, Matplotlib, seaborn, SciPy, scikit-learn, Google Colab

## Education
- B.A., Economics-Mathematics | Whitman College

## Projects
### Mini-Project 1: Collecting & Analyzing Phone Sensor Data

Used a phone's accelerometer (Physics Toolbox app) to estimate a group member's height by dropping the phone from forehead level and recording z-axis acceleration. In **Python**, I calibrated the signal against the stationary readings, then numerically integrated acceleration twice with `cumsum` to get velocity and position. The estimate came out to **1.707 m** against an actual height of about **1.73 m** (5'7"). I wrapped the steps in a reusable function and ran it on each group member's recording. In a second experiment, I used the phone's magnetometer to see how rotating the phone changes the measured magnetic field. The components shifted direction with each rotation, as expected, but the total magnitude also varied (from 42.1 to 50.1), which points to nearby objects, small changes in position, or sensor calibration effects.

![Phone Drop Acceleration](assets/img/phone_drop_acceleration.png)

### Mini-Project 2: Analyzing Personal Data

Analyzed **10,000** timestamps from my exported Spotify streaming history (October 2025 to April 2026) to find time-based patterns in my listening habits using **pandas** and **Matplotlib**. On average, a listening event ended about every 30 minutes. My busiest day was February 17, 2026, with 187 events, and February 2026 was my most active month (1,888 events). Most listening happened between 4 PM and 10 PM UTC. I then merged my daily listening counts with NOAA daily weather data to ask whether weather affects how much I listen. Correlations with precipitation (0.065), maximum temperature (-0.029), and minimum temperature (-0.112) were all very weak, so weather had little relationship with my listening activity.

![Daily Spotify Listening Activity](assets/img/spotify_daily_listening.png)

### Mini-Project 3: Cluster Analysis & Visualization on U.S. Cities Parks & Recreation Data

Applied hierarchical and k-means clustering in **Python** (SciPy, scikit-learn) to 2024 parks and recreation data for 100 U.S. cities. I normalized the features first. Hierarchical clustering (Ward linkage) on parks per 10,000 residents and investment dollars separated cities into low-investment, moderate-investment, and outlier groups, with **Irvine, CA** alone in its own cluster (1,067 investment dollars and 10.5 parks per 10,000 residents). K-means on population and acres per 1,000 people singled out **Anchorage, AK** (3,022 acres per 1,000 people) and **New York, NY** (8.7 million residents). A final k-means model on all numeric features, with k = 15 chosen by the elbow method, grouped cities by their recreation facilities, parkland, population, and investment. I compared those groups with a heatmap of each cluster's average feature values.

![Parks Hierarchical Clusters](assets/img/parks_hierarchical_clusters.png)

