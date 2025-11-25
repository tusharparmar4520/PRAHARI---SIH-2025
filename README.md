# 🌐 PRAHARI 

PRAHARI is an integrated platform combining crowdsourced citizen hazard reports, social media analytics, and government early-warning systems. Designed for **SIH 2025**, it provides real-time hazard detection, hotspot mapping, and AI-driven insights to support faster and more informed disaster response.

---

## 🚀 Key Features

### 📱 1. Citizen App
- Geo-tagged hazard reports with photos/videos  
- Offline-first architecture  
- Multilingual interface  
- Cloudinary-based media upload  
- Emergency push notifications  

### 🗺️ 2. Dashboard & Hotspot Analysis
- Real-time interactive map  
- Hotspot detection using geospatial clustering  
- Severity and category filters  
- Role-based access (Admin / Analyst / Officer)  

### 💬 3. Social Media Insights
- Twitter data trend monitoring  
- Keyword-based hazard detection  
- Urgency tagging  
- Roadmap: misinformation detection + sentiment analysis using NLP  

### 🛰️ 4. Government Integration
- INCOIS early-warning API  
- Automatic sync of flood, tsunami, coastal warnings  
- Alerts pushed instantly to citizen app users  

---

## 🧩 System Architecture

Citizen App → API Gateway → Node.js Backend → MongoDB
↓ ↓
Social Media Engine INCOIS API
↓
Dashboard + Hotspots


---

## ⚙️ Technical Approach

### 🔧 Backend & Core
- Node.js + Express  
- MongoDB (geospatial data)  
- API Gateway architecture  
- Cloudinary for media storage  

### 🤖 AI / NLP Engine
- Multilingual hazard text classification  
- Sentiment & urgency analysis  
- Noise and misinformation filtering  

### 🖥️ Visualization
- Mapbox / Leaflet interactive map  
- Geospatial hotspot clustering  
- Real-time map data updates  

---

## 🔄 Process Flow

1. Citizen submits a hazard report  
2. Backend validates and enriches data  
3. Media uploaded to Cloudinary  
4. NLP engine assigns urgency & category  
5. Dashboard displays report on the map  
6. Hotspot clustering updates  
7. INCOIS alerts integrated & pushed to users  

---

## 🔗 Prototype Link
https://prahari-saviour.onrender.com

---

## 🙌 Credits

### 👥 Team PRAHARI
This project is proudly developed by **Team PRAHARI** for **Smart India Hackathon 2025**.  

---

