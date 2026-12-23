
# 🌱 SASYAM — AI-Powered Smart Agriculture Advisory System

## 🚀 Live Application

Try the deployed SASYAM application here:

**[Open SASYAM – AI-Powered Smart Agriculture Advisory System](https://sasyam-app.streamlit.app/)**


<p align="center">
  <strong>Smart Farming • Machine Learning • Weather Intelligence • Digital Agriculture</strong>
</p>

<p align="center">
  An integrated agricultural advisory platform designed to help farmers make more informed decisions through data-driven insights and an accessible multilingual interface.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Framework-Streamlit-red?logo=streamlit&logoColor=white" alt="Streamlit"/>
  <img src="https://img.shields.io/badge/Machine%20Learning-Scikit--learn-orange?logo=scikitlearn&logoColor=white" alt="Scikit-learn"/>
  <img src="https://img.shields.io/badge/Language-English%20%7C%20Hindi-green" alt="Languages"/>
  <img src="https://img.shields.io/badge/Project-Academic%20Prototype-purple" alt="Project"/>
</p>

---

## 📌 Overview

**SASYAM** is an AI-powered Smart Agriculture Advisory System developed by **Team TetraBytes** at Noida International University.

The project aims to bring essential agricultural support features into one web-based platform. It combines crop recommendation, weather information, environmental monitoring, farm management, analytics, and a multilingual farm assistant.

The goal is to make agricultural information easier to access and understand, particularly for farmers who need practical guidance without using complicated software.

SASYAM is being developed as a modular prototype using Python and Streamlit, with machine learning and external data services supporting selected features.

## 🎯 Problem Statement

Farmers often make important decisions about crop selection, irrigation, and farm management using fragmented information or traditional methods.

A lack of accessible, timely, and understandable agricultural information can lead to:

- Selection of crops unsuitable for local conditions.
- Inefficient use of water and other resources.
- Difficulty accessing weather-related information.
- Delayed awareness of potential crop health issues.
- Limited access to digital agricultural guidance in local languages.

SASYAM aims to address these challenges through a single, user-friendly digital platform.

## ✨ Key Features

The application is organized into seven modules:

| Module | Description |
|---|---|
| 📊 Dashboard | Displays environmental parameters such as soil moisture, temperature, humidity, and pH using prototype sensor readings. |
| 🌦️ Weather Intelligence | Retrieves weather information for a selected location through the OpenWeatherMap API. |
| 🌾 Crop Advisor | Uses a Decision Tree-based machine learning pipeline to recommend suitable crops based on agricultural input parameters. |
| 🍃 Disease Detection | Includes the image-upload interface and validation workflow; trained disease-model integration is a future development task. |
| 💬 Farm Assistant | Provides predefined agricultural guidance in English and Hindi for supported topics. |
| 🚜 Field Management | Allows users to add and view farm details during the current application session. |
| 📈 Analytics Dashboard | Presents statistical summaries and visualizations of available environmental readings. |

## 🧠 Machine Learning Approach

### Crop Recommendation

The Crop Advisor uses a **Decision Tree Classifier** implemented with Scikit-learn.

The model is designed to use agricultural parameters to identify suitable crop categories.

**Key components:**
- Crop recommendation dataset.
- Data preparation and preprocessing.
- Model training through `train_crop_model.py`.
- Prediction logic and recommendation output.
- Model report generation.

The crop model needs to be trained locally using the dataset before its predictions can be used in the application.

### Disease Detection

The project includes a disease-detection module concept based on leaf image analysis.

The current repository includes image preparation and model-training scripts, but the README does not yet confirm an available, trained model integrated into the running application. Completing and validating this component remains part of the development roadmap.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend / Web Framework | Streamlit |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Image Processing | OpenCV, Pillow |
| Deep Learning Development | TensorFlow |
| Weather Integration | OpenWeatherMap API |
| Data Visualization | Streamlit charts |
| Version Control | Git & GitHub |

## 📂 Project Structure

```text
sasyam-app/
│
├── app.py
├── logic.py
├── i18n.py
├── knowledge_base.py
│
├── data/
│   └── raw/
│
├── models/
│
├── fetch_datasets.py
├── prepare_plantvillage.py
├── train_crop_model.py
├── train_disease_model.py
│
├── test_logic.py
├── DATASETS.md
│
├── requirements.txt
├── requirements-train.txt
└── README.md
```

## ⚙️ Installation and Setup

Follow these steps to run SASYAM locally.

### 1. Clone the repository

```bash
git clone https://github.com/KhushiGupta13/sasyam-app.git
cd sasyam-app
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Windows**
```bash
.venv\Scripts\activate
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Prepare the crop recommendation dataset

The Crop Advisor uses the Crop Recommendation Dataset.

Configure your Kaggle API credentials and run:

```bash
python fetch_datasets.py
python train_crop_model.py
```

Alternatively, download the dataset manually and place `Crop_recommendation.csv` inside:

```text
data/raw/
```

Dataset source:

https://www.kaggle.com/datasets/atharvaingle/crop-recommendation-dataset

### 5. Configure weather API

Create an API key through OpenWeatherMap.

Configure the environment variable:

```env
OPENWEATHER_API_KEY=your_api_key_here
```

Keep API keys private. Do not upload your `.env` file or credentials to GitHub.

### 6. Run the application

```bash
streamlit run app.py
```

Open the local URL displayed in your terminal to access the application.

## 🧪 Testing

The repository includes a test file for checking the application logic.

Run:

```bash
python test_logic.py
```

The tests use generated data and can run without downloading the crop dataset.

## 📚 Datasets and Data Sources

| Dataset / Source | Purpose |
|---|---|
| Crop Recommendation Dataset | Training the crop recommendation model |
| PlantVillage Dataset | Reference dataset for the planned plant disease detection workflow |
| OpenWeatherMap API | Retrieving weather information |
| Simulated Sensor Readings | Demonstrating environmental monitoring and analytics |

For additional dataset details, refer to [`DATASETS.md`](DATASETS.md).

## 🏗️ System Architecture

SASYAM follows a modular architecture with three main layers:

1. **Presentation Layer:** Streamlit interface through which users interact with the system.
2. **Business Logic Layer:** Python functions for crop recommendations, weather processing, application logic, and analytics.
3. **Data Layer:** Dataset files, model artifacts, session-based application data, and configuration.

This modular design makes it easier to maintain individual components and extend the application over time.

## 👩‍💻 Team TetraBytes

Developed as a collaborative academic project at **Noida International University**.

| Team Member | Responsibility |
|---|---|
| Bhumika Giri | Frontend development and UI design |
| Khushi Gupta | Backend development and machine learning integration |
| Dipika Gupta | Database design and data organization |
| Arti Kumari | Testing and technical documentation |

### My Contribution — Khushi Gupta

I worked primarily on the backend development and machine learning integration of SASYAM.

My contributions include:

- Working on the backend application logic and recommendation pipeline.
- Developing the crop recommendation workflow using a Decision Tree-based approach.
- Working with agricultural datasets for machine learning.
- Integrating backend components with the Streamlit application.
- Working on the integration of weather and other application modules.

## 🚧 Current Limitations

SASYAM is an academic prototype and has limitations that are important to acknowledge:

- Environmental readings are simulated; physical IoT sensors are not connected.
- The crop recommendation model requires local dataset preparation and training.
- A trained disease detection model is not yet confirmed as integrated into the current application.
- Weather functionality requires a valid OpenWeatherMap API key.
- Field records are maintained within the current application session.
- Agricultural recommendations require further validation under real farming conditions.

## 🚀 Future Enhancements

Planned improvements include:

- Integration of physical IoT sensors for real-time field monitoring.
- Completion and validation of the plant disease detection model.
- Persistent database integration for farm and user records.
- Expansion of multilingual support to additional Indian languages.
- Improved mobile responsiveness and user experience.
- Cloud deployment and secure user authentication.
- Field testing and feedback from farmers and agricultural experts.

## 🌍 Vision

Our vision is to make agricultural technology more accessible by combining machine learning, environmental information, and user-friendly digital tools.

SASYAM represents an effort to connect software engineering with real-world agricultural challenges and explore how intelligent systems can support more informed farming decisions.

---

<p align="center">
  <strong>🌱 SASYAM — Growing Smarter, Farming Better.</strong>
  <br/>
  Developed with ❤️ by Team TetraBytes
</p>
