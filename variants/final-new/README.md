# EcoFlight AI

## Overview

Aviation or sustainability analytics/application project.

## Tech Stack

Python, HTML/CSS, JavaScript

## Project Contents

This repository contains the source code and related files for this project as recovered from the local project archive. It may include coursework, prototypes, demos, notebooks, dashboards, firmware/app code, assets, and supporting documentation depending on the original folder.

## Repository Notes

- Original local path: `C:\Users\shrut\Downloads\EcoFlight_AI_final_new\EcoFlight_AI`
- Portfolio category: General Project
- Published repo name: `ecoflight-ai-3`
- Generated README created during portfolio repository archival.

## How To Use

Inspect the project files for framework-specific setup. Common entry points include README instructions, package manifests, notebooks, Python scripts, app folders, dashboard folders, or firmware/toolchain project files.

---

## Original README

# EcoFlight AI ðŸ›«

**4D Trajectory Optimization for Sustainable Aviation**

Built for UNH Hackathon 2026 | Team: Gunny & Shruti

---

## ðŸŽ¯ What Makes Us Win

### Differentiation from other teams:

| Feature | Other Teams | EcoFlight AI |
|---------|-------------|--------------|
| **Route Dimension** | 2D (flat map) | **4D** (lat, lon, altitude, time) |
| **Descent Phase** | Ignored | **CDO optimization** (3 tons COâ‚‚ saved per landing) |
| **Weather** | Random/synthetic | **NOAA Aviation Weather API** (real wind data) |
| **User Control** | Fixed output | **Multi-objective** (fuel vs time slider) |
| **Model** | Black box ML | **Physics-based + ML hybrid** (BADA aircraft models) |

### Research-Backed Performance

- **3.67% fuel savings** - validated in 2025 predict-then-optimize study
- **3,000 kg COâ‚‚ saved per approach** - 4AIR CDO analysis
- **13.1% time reduction** - bi-level optimization research

---

## ðŸš€ Quick Start

### Backend

```bash
cd backend
pip install -r requirements.txt
python main.py
```

Backend runs on `http://localhost:8000`

### Frontend

```bash
cd frontend
pip install -r requirements.txt
streamlit run app.py
```

Frontend runs on `http://localhost:8501`

---

## ðŸ“Š System Architecture

```
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”     â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”     â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚   Streamlit     â”‚â”€â”€â”€â”€â–¶â”‚   FastAPI        â”‚â”€â”€â”€â”€â–¶â”‚   NOAA Weather  â”‚
â”‚   Frontend      â”‚â—„â”€â”€â”€â”€â”‚   Backend        â”‚â—„â”€â”€â”€â”€â”‚   API           â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜     â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜     â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                               â”‚
                               â–¼
                        â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
                        â”‚ 4D Optimizer     â”‚
                        â”‚ â€¢ A* Pathfinding â”‚
                        â”‚ â€¢ CDO Integrationâ”‚
                        â”‚ â€¢ BADA Physics   â”‚
                        â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

---

## ðŸ”¬ Technical Highlights

### 1. 4D Trajectory Optimization

Optimizes across four dimensions:
- **Latitude/Longitude**: Lateral route
- **Altitude**: Step climb profile (as fuel burns, aircraft climbs)
- **Time**: Departure time optimization for wind patterns

### 2. Continuous Descent Operations (CDO)

- Traditional: Step-down approach (burn fuel at each level)
- **Our CDO**: Continuous glide from cruise to runway
- **Impact**: Up to 3,000 kg COâ‚‚ saved per landing

### 3. Wind-Aware Routing

- Fetches real NOAA Aviation Weather data
- Exploits jet streams for tailwinds
- Climbs above headwinds
- Dynamic lateral offset to optimize wind angle

### 4. Multi-Objective Cost Function

Users choose priority:
- **ðŸŒ± Fuel Mode**: 80% fuel / 20% time (maximum eco)
- **âš–ï¸ Balanced**: 50/50 (default)
- **âš¡ Speed Mode**: 20% fuel / 80% time (schedule critical)

---

## ðŸ“ˆ Sample Results

**Route**: New York JFK â†’ Los Angeles LAX  
**Aircraft**: Boeing 737-800  
**Priority**: Balanced

| Metric | Direct Route | Optimized | Savings |
|--------|-------------|-------------|---------|
| Fuel Burn | 5,200 kg | 4,850 kg | **350 kg (6.7%)** |
| COâ‚‚ Emissions | 16.4 tons | 15.3 tons | **1.1 tons** |
| Flight Cost | $4,160 | $3,880 | **$280** |
| CDO Arrival | No | **Yes** | **+3,000 kg COâ‚‚** |

---

## ðŸŽ¤ Pitch Structure (3 minutes)

1. **Hook** (30s): "Aviation produces 2.5% of global COâ‚‚. Every flight optimized saves 350kg fuel."

2. **Problem** (30s): "Current flight planning is 2D. Pilots miss fuel savings from altitude optimization and continuous descent."

3. **Solution** (60s): Demo the app showing:
   - 4D trajectory visualization
   - CDO savings
   - Real weather impact

4. **Impact** (30s): "If all US flights used this: 1.2M tons COâ‚‚ avoided = 253K cars off road"

5. **Ask** (30s): "We need partnerships with airlines for real flight data validation"

---

## ðŸ› ï¸ Tech Stack

- **Backend**: FastAPI, Python, BADA physics models
- **Frontend**: Streamlit, Folium, Plotly
- **Weather**: NOAA Aviation Weather API
- **Optimization**: Custom A* with multi-objective cost function

---

## ðŸ“š References

1. "A reliable predict-then-optimize approach for minimizing aircraft fuel consumption" - TRB 2025
2. "Continuous Descent Operations" - 4AIR Analysis
3. "Real-time bi-level aircraft trajectory optimisation" - Springer 2025
4. NOAA Aviation Weather Center API Documentation
5. EUROCONTROL BADA Aircraft Performance Models

---

## ðŸ† Why We Win

âœ… **Real research foundation** (not made-up numbers)  
âœ… **4D optimization** (others do 2D)  
âœ… **CDO integration** (others ignore landing)  
âœ… **Live weather data** (not synthetic)  
âœ… **Working demo** with 10 US routes  
âœ… **Clear environmental + economic impact**  

**Built by**: Gunny (Backend/ML) & Shruti (Frontend/UX)  
**Location**: University of New Haven Hackathon 2026

