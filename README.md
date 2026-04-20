# Predictive Political Strategy Matrix — Metropolis North

![Dashboard Preview](https://img.shields.io/badge/Status-Live-success?style=for-the-badge)
![Tech](https://img.shields.io/badge/Tech-HTML5%20%7C%20CSS3%20%7C%20JS-blue?style=for-the-badge)
![Deployment](https://img.shields.io/badge/Deployment-Vercel-black?style=for-the-badge)

A premium, single-file political intelligence dashboard for campaign strategists. This tool fuses OSINT sentiment, demographic analysis, incumbency metrics, and historical voting patterns into a unified predictive matrix.

## 🚀 Live Demo
**View the Live Dashboard:** [https://political-strategy-matrix.vercel.app](https://political-strategy-matrix.vercel.app)

---

## 📊 Core Features

### 1. Probability of Win (PoW) Forecasting
- **Dynamic Scenarios**: Adjust voter turnout (40%–90%) to see real-time shifts in win probability.
- **Interpolation Logic**: Uses a multi-point mathematical model to estimate outcomes between historical steps.
- **Visual Feedback**: Interactive SVG donut charts and "Projected Leader" badges.

### 2. Strategic Factor Matrix
- **Weighted Analysis**: Evaluates candidates across 6 dimensions:
  - Incumbency Effect
  - Party Strength
  - Past Work (OSINT Verified)
  - Personal Base
  - Religious / Caste Bloc
  - Digital Sentiment
- **Gap Alerts**: Automated strategic alerts highlighting critical weaknesses (e.g., Digital Sentiment vs. Party Strength).

### 3. OSINT Sentiment Engine
- **Platform Breakdown**: Grouped analysis of Twitter/X, Facebook, YouTube, WhatsApp, and Forums.
- **Sentiment Polarity**: Tracking Positive, Neutral, and Negative trends.
- **Trending Keywords**: Pillar-based keyword tags for each candidate's digital footprint.

### 4. Swing Analysis & Risk Mapping
- **Simulator**: Test the impact of undecided voter swings and anti-incumbency growth.
- **Interactive Ward Map**: SVG-based constituency risk map with 12 interactive zones and detailed tooltips.
- **Critical Turning Points**: Timeline of events expected to shift the outcome.

---

## 🛠️ Technology Stack
- **Frontend**: Vanilla HTML5, CSS3 (CSS Grid & Custom Properties).
- **Logic**: Vanilla JavaScript ES6 (No frameworks).
- **Charts**: [Chart.js](https://www.chartjs.org/) (Grouped bar charts).
- **Visuals**: Embedded SVG for interactive maps and circular charts.

---

## 📥 Local Setup
No build tools or installation required.
1. Clone this repository:
   ```bash
   git clone https://github.com/chennayaswanth/political-strategy-matrix.git
   ```
2. Open `index.html` in any modern web browser.

---

## ⚖️ Disclaimer
This dashboard is a strategic intelligence tool for simulation purposes. All data points in this demonstration are synthetic and designed to showcase the analytical capabilities of the **CYBERJOAR AI OC.41335** framework.
