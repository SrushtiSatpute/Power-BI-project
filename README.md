# Airline Delay Analysis 


 ## Overview
This report aims to conduct an in-depth analysis of flight data to understand trends, patterns, seasonal variations, and factors contributing to flight delays, which will enable stakeholders to make informed decisions that improve operational efficiency and customer satisfaction.
 
## Dataset

- **Source**
 The dataset was obtained from Zoomcharts as part of its January 2025 challenge.

 - **Key Fields in the Dataset**

| Field | Description |
|---------|------------|
| **Year** | Year of the flight |
| **Month** | Month of the flight |
| **Carrier ID** | Unique identifier of the airline |
| **Carrier Name** | Full airline name |
| **Airport (3 Letter Code)** | Three-letter airport code |
| **Airport Name** | Full airport name |
| **Latitude** | Airport latitude |
| **Longitude** | Airport longitude |
| **Total Flights Arrival** | Total arriving flights |
| **Total Arrivals >15 Delay (Minutes)** | Flights delayed by more than 15 minutes |
| **Total Delays Due to Carrier's Reasons** | Delays resulting from airline operations, maintenance, and crew issues |
| **Total Delays Due to Weather** | Delays caused by weather conditions |
| **Total Delays Due to National Aviation Systems** | Delays caused by ATC and airport infrastructure constraints |
| **Total Delays Due to Security Breach** | Delays resulting from security incidents |
| **Total Delays Due to Late Aircraft** | Delays caused by late-arriving aircraft |
| **Total Cancelled Flights** | Total cancelled flights |
| **Total Diverted Flights** | Total diverted flights |
| **Delay Due to Late Arrival (Minutes)** | Delay minutes due to late-arriving flights |
| **Delays Due to Carriers' Reasons (Minutes)** | Delay minutes due to airline operations |
| **Delays Due to Weather (Minutes)** | Delay minutes due to weather |
| **Delays Due to National Aviation Systems (Minutes)** | Delay minutes due to ATC and airport constraints |
| **Delays Due to Security Breach (Minutes)** | Delay minutes due to security incidents |
| **Delays Due to Late Aircraft (Minutes)** | Delay minutes due to late-arriving aircraft |  


## Key Business Questions Answered

1. What are the busiest months and airports for flights?

2. Which months experience the highest delay rates?

3. How do delay patterns vary across different airlines?

4. What are the primary causes of delays (e.g., carrier reasons, weather, late aircraft)?

5. Which airports are most affected by weather-related delays?

6. How do delays differ between peak and off-peak seasons?

7. What percentage of total flights experience delays of over 15 minutes?

8. Which airlines and airports show the best on-time performance?


## 📊 Dashboard Structure

The report is designed using 3 pages and built on a 16:9 (1920×1080) canvas.

**Page 1** - **Overall Page**

Provides a high-level summary of airline operations and performance metrics.

- *Key Metrics*
  
   - Total Flight Arrivals
   - Total Flight Delays
   - Total Cancelled Flights
   - Total Diverted Flights
   - On-Time Rate
     
- *Visualizations*
  
   - Monthly Flight Arrival Trends
   - Delay Percentage (>15 Minutes)
   - Primary Causes of Delays

**Page 2** - **Details Page**

Provides detailed insights into airport activity and airline performance.

- *Visualizations*
  
   - Arrivals vs Delayed Flights by Airport
   - Most On-Time Airports
   - Busiest Airports Heat Map
   - Monthly Delay Rate by Airline
   - Top 3 Airlines with Highest Delay Rates
   - Top 3 Airlines with Lowest Delay Rates

**Page 3** - **Delay cause analysis**

Focuses on understanding the factors contributing to flight delays.

- *Delay Categories*
  
   - Late Aircraft Delays
   - National Aviation System Delays
   - Carrier Delays
   - Weather Delays
   - Security Delays
      
- *Visualizations*
  
  - Total Flight Delays by Airports| Airlines
  - Interactive Delay Map using Airport Locations


  ## Tools & Techniques Used

  - **Power BI**
     - Power Query
     -  DAX (Data Analysis Expressions)
     -  Data Modelling
     -  Measures and Calculated Fields
    
  
<img width="1398" height="782" alt="Screenshot 2026-12-01 201925" src="https://github.com/user-attachments/assets/4582550f-3a2d-4376-b753-268a1cac685c" />



<img width="1323" height="772" alt="Screenshot 2026-12-01 202008" src="https://github.com/user-attachments/assets/61ca1ea0-686f-4287-b2a2-4079064f77a4" />



<img width="1292" height="717" alt="image" src="https://github.com/user-attachments/assets/1fa5daaf-277e-41f2-bd9a-18a897dd299c" />
