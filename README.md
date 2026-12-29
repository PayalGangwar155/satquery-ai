# 🛰️ SatQuery AI
### AI-Powered Multimodal Remote Sensing Assistant

**SatQuery AI** is an AI-powered remote sensing platform designed to make satellite imagery analysis easier through natural language interaction. It aims to help users query, understand, and analyze complex geospatial data using a Vision-Language Model (VLM).

The platform focuses on multimodal satellite imagery, including **Optical, Multispectral, SAR, and Multitemporal data**, enabling users to explore satellite observations through natural language queries.

> **SIH 2026 | Problem Statement ID: SIH26167**  
> **Team: HackHive**  
> **Status: Developing**

---

## 🌍 Problem Statement

Satellite imagery contains valuable information for agriculture, disaster management, environmental monitoring, urban planning, and other geospatial applications.

However, analyzing different types of satellite imagery often requires specialized remote sensing knowledge, technical tools, and complex workflows.

SatQuery AI aims to simplify this process by introducing a natural-language interface powered by AI, making remote sensing analysis more accessible and interactive.

## 💡 Our Solution

SatQuery AI combines geospatial visualization with AI-powered image understanding to provide an intuitive satellite data analysis experience.

The proposed system focuses on:

- Natural language querying of satellite imagery.
- Multimodal analysis of Optical, Multispectral, and SAR imagery.
- Understanding changes across multiple time periods.
- Interactive geospatial visualization.
- AI-assisted interpretation of satellite observations.

## ✨ Key Features

- **Natural Language Interaction:** Explore satellite imagery using text-based queries.
- **Multimodal Image Understanding:** Designed to work with different satellite imagery modalities.
- **Temporal Analysis:** Support for understanding changes across multiple observations.
- **Geospatial Visualization:** Interactive map-based exploration.
- **AI-Powered Insights:** Vision-Language Model-based interpretation of remote sensing imagery.

## 🧠 Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React.js, Vite, JavaScript |
| Mapping | MapLibre GL |
| Backend | Python, FastAPI |
| AI/ML | Vision-Language Models, Computer Vision |
| Data Domain | Remote Sensing, Satellite Imagery |
| Deployment | Vercel, Render |

## 🏗️ System Architecture

The proposed workflow:

1. **User Input:** User submits a natural-language query.
2. **Data Selection:** Relevant satellite imagery and geospatial data are selected.
3. **AI Processing:** The backend processes the request using the VLM-based analysis pipeline.
4. **Result Generation:** The system generates an interpretation of the satellite observations.
5. **Visualization:** Results are presented through an interactive map-based interface.

## 🗂️ Project Structure

```text
SatQuery-AI/
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   └── ...
│
├── README.md
└── .gitignore
```

*Note: Update this structure to match the actual repository files.*

## ⚙️ Getting Started

### Prerequisites

- Node.js and npm
- Python 3.10+
- Git

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd SatQuery-AI
```

### 2. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

### 3. Backend Setup

Open another terminal:

```bash
cd backend
python -m venv venv
```

Activate the virtual environment:

**Windows:**
```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI server:

```bash
uvicorn main:app --reload
```

*Adjust the setup commands if your actual entry-point files or directory names differ.*

## 🎯 Applications

- Agricultural monitoring
- Environmental change detection
- Disaster assessment
- Urban development analysis
- Land-use and land-cover monitoring
- Satellite image interpretation

## 🚀 Future Scope

- Integration of additional satellite data sources.
- Improved multimodal Vision-Language Model capabilities.
- Advanced change detection and temporal analysis.
- More detailed geospatial insights.
- Support for larger-scale remote sensing datasets.

## 👥 Team HackHive

Developed as part of **Smart India Hackathon 2026**.

**Team Members:**
- Payal Gangwar – Team Lead
- Kanal Pandey
- Anushka Mishra
- Naman Rana

## 📌 Project Information

| Detail | Information |
|---|---|
| Project | SatQuery AI |
| Event | Smart India Hackathon 2026 |
| Problem ID | SIH26167 |
| Team | HackHive |
| Domain | AI/ML, Computer Vision, Remote Sensing |
| Status | In Development |

---

**SatQuery AI — Making Satellite Intelligence Accessible Through Natural Language.**
