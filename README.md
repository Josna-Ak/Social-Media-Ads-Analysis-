# 📊 Social Media Advertisement Performance Analysis

## 💡 Problem Statement
Analyze social media advertisement campaign data to evaluate effectiveness, user engagement, and identify strategies to optimize audience targeting and maximize conversions.

---

## 🎯 Key Objectives
- Analyze campaign dataset using Python (Pandas, Matplotlib, Seaborn)  
- Identify user engagement patterns (peak days/times) and ad format preferences by age group  
- Evaluate cost-effectiveness of campaigns  
- Visualize results through graphs

---

## 🗂 Dataset Overview
- **ads:** ad_id, campaign_id, ad_platform, ad_type, target_gender, target_age_group, target_interests  
- **ads_events:** ad_id, user_id, timestamp, event_type (Impression, Click, Like, Share, Comment, Purchase)  
- **campaign:** campaign_id, start_date, end_date, budget  
- **users:** user_id, user_gender, user_age, age_group, country, location, interests  
- **Merged DataFrame:** Combines all tables to connect users, ads, campaigns, and interactions  

---

## 📊 Metrics
- **Engagement Rate** = (Click + Like + Comment + Share + Purchase) / Impression × 100  
- **Event per Dollar** = Total Interactions / Budget  
- **CTR** = Click / Impression × 100  
- **CVR** = Purchase / Click × 100  

---

## 📈 Key Results

### Peak Engagement Times
<p align="center">
  <img src="images/engagement_day.png" alt="Engagement by Day" width="500">
</p>

- Highest engagement on Friday afternoons, Thursday mornings, and Saturday afternoons  
- **Business Value:** Schedule ads during peak periods  

---

### Ad Format by Age Group
<p align="center">
  <img src="images/ad_format_age.png" alt="Ad Format by Age" width="500">
</p>

- Younger users engaged equally across formats; older users prefer images/videos  
- **Business Value:** Choose ad formats by demographics  

---

### Campaign Cost-Effectiveness
<p align="center">
  <img src="images/cost_conversion.png" alt="Cost per Dollar" width="500">
</p>

- Most campaigns <0.75 units efficiency; Campaign 42 reached 2.0  
- **Business Value:** Prioritize high ROI campaigns  

---

### Platform Distribution
<p align="center">
  <img src="images/platform_interaction.png" alt="Platform Interaction" width="500">
</p>

- Facebook has more interaction comapred to instagram 
---

### Geographic Insights
<p align="center">
  <img src="images/user_per_country.png" alt="User per Country" width="500">
</p>

- Engagement varies by country, guiding regional targeting .USA having the highest interaction 

---

## 📝 Conclusion
- Focus on peak engagement times  
- Select ad formats based on demographics  
- Optimize budget allocation for high ROI campaigns  
- Leverage platform & regional insights for better targeting  

---

## 🔮 Future Work
- Build dynamic dashboards in Power BI for real-time monitoring of campaign performance
