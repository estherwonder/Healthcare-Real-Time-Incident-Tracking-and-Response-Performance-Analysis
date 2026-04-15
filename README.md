# Healthcare-Real-Time-Incident-Tracking-and-Response-Performance-Analysis

## Business Context
The company is a key player in the emergency services sector, providing critical care and transportation in response to medical emergencies, accidents, and natural disasters. It offers a wide range of services, including:
  - **Emergency Medical Transport**: Rapid response ambulance and medical transport services.
  - **Patient Monitoring**: Continuous health monitoring and reporting for patients in transit.
  - **Incident Management**: Real-time emergency response coordination for hospitals, clinics, and public health organizations.
  - **Community Health Initiatives**: Public health programs and emergency preparedness services.

## Business Problem
Emergency response operations were hindered by:
- Manual incident logging processes
- Data inconsistencies and inaccuracies
- Delayed reporting and lack of real-time insights
  
These challenges impacted operational efficiency, decision-making speed, and ultimately patient outcomes.

## Project Objectives
- Automate incident logging using Microsoft Forms
- Build real-time dashboards in Looker Studio
- Ensure accurate, integrated data via Power Automate and Google Sheets
- Monitor KPIs like response time and patient outcomes
- Provide real-time insights for dynamic decision-making

## Key Business Questions
- How are incidents distributed across type, priority, location, and demographics?
- When and where do incidents occur most frequently?
- How efficient is the response system in terms of response time, teams, and modes?
- What factors (priority, intervention, escalation) impact response outcomes and performance?

These questions drive the analysis by uncovering incident trends, evaluating response efficiency, and identifying factors that impact operational performance and patient outcomes.

## Key Insights
<img width="1708" height="986" alt="image" src="https://github.com/user-attachments/assets/ad98ed89-2ccb-4b93-867d-11c3826a21f7" />

<img width="1716" height="986" alt="image" src="https://github.com/user-attachments/assets/27c2a895-f049-4c7e-a5c9-d554edbf418a" />

Link to Interactive Dashboard: https://datastudio.google.com/reporting/e24f70fd-49a0-4ad0-9c54-0a11c23d4041
### Key Performance Indicators (KPIs)
- Total Incidents: 3,000
- Average Incidents per Day: ~8
- Critical Incidents: 36.2%
- Average Response Time: 37.83 minutes
- Escalation Rate: 36.43%

### Incidents Trend and Overview
1. Mental health crisis account for the highest share of incidents (595 cases), followed by panic attacks (503) and welfare checks (488), highlighting a strong need for mental health-focused response services.
2. High-priority incidents represent the largest proportion (36.2%), closely followed by medium priority (33.2%), indicating a significant volume of urgent cases requiring rapid intervention.
3. Greater London records the highest number of incidents (880), significantly higher than other regions, suggesting a concentration of demand in this area.
4. Over 50% of incidents occur at home (1,677 cases), emphasizing the importance of in-home response strategies
5. Incident volumes peak in September and October (265 each), while November shows the lowest activity (217), suggesting potential seasonal trends.
6. The 31–45 age group accounts for the highest proportion of incidents (37.8%), followed by 18–30 (25.3%), indicating higher incident rates among the working-age population.
   
### Response Performance and Efficiency Insight
1. Virtual support has the highest average response time (47.69 minutes), while ambulance dispatch demonstrates the fastest response, highlighting efficiency differences across response modes.
2. Response times across team range between 36–39 minutes, with Crisis Team North showing the highest average (39.5 minutes), indicating potential areas for performance optimization.
3. Critical priority incidents receive the fastest response (14.03 minutes), while low-risk cases experience significantly longer response times (89.07 minutes), reflecting prioritization in operations.
4. Response times are high in September (40.74 mins) and October (39.03 mins), aligning with peak incident periods and suggesting capacity strain during high-demand months.
5. Remote counselling records the highest response time (43.49 minutes), while emergency transport is the most time-efficient intervention (32 minutes).
6. Cases resulting in admission for observation have the fastest response (22.14 minutes), while cases with no contact made have the longest delays (48.51 minutes), indicating potential inefficiencies in engagement

## Recommendation
1. Strengthen Mental Health Response Capacity
    - Deploy specialized mental health response teams
    - Increase training for handling mental health crisis
2. Optimize Resource Allocation in High-Demand Regions
    - Increase staff in high-incident regions like Greater London
    - Use data to pre-position teams in peak areas
3. Reduce Response Time for Low-Priority & Virtual Cases
    - Improve workflows for virtual support (highest delays)
    - Set response time targets across all priority levels
4. Plan for Peak Periods
    - Increase staffing during high-demand months (Sept–Oct)
    - Adjust shifts based on time-of-day trends
5. Improve Dispatch & Response Efficiency
    - Ensure incidents are assigned to teams faster and identify and support slower-performing teams
    - Standardize how teams respond to incidents and reduce delays between dispatch and arrival

## Tools & Technologies
- Data Storage: Google Sheets
- Analysis and Visualization: Looker Studio (Data Studio)
- Automation: Power Automate
- Data Collection: Microsoft Forms

## Data Processing & Analysis

The dataset consisted of ~3,000 incident records stored in Google Sheets. A structured data processing workflow was applied to ensure high-quality analysis.
- Data Cleaning
    - Removed duplicate records
    - Standardized data types (dates, numerical fields, categories) H
    - andled missing values to improve dataset completeness
- Feature Engineering
  New fields were created to enhance analysis:
    - Age Groups (demographic segmentation)
    - Escalation Flag (incident escalation tracking)
    - Average Incidents per Day
- KPI Definition
  Key metrics were defined to evaluate performance:
    - Total Incidents
    - Average Incidents per Day
    - Critical Incidents
    - Average Response Time
    - Escalation Rate
- Automation Workflow
  A real-time data pipeline was implemented:
    - Incident data captured via Microsoft Forms
    - Power Automate triggers on submission
    - Data stored in Google Sheets
    - Dashboards auto-update in Looker Studio
  <img width="1556" height="898" alt="image" src="https://github.com/user-attachments/assets/ee5254e2-cbab-4ea4-8b2c-7356ce0de8f9" />

Result: Fully automated, real-time reporting system. This transformed the system from static reporting → real-time intelligence

## Business Impact
This solution provides a scalable framework for:
- Real-time emergency response monitoring
- Data-driven resource allocation
- Improved patient outcomes
