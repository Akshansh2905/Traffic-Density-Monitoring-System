# Traffic Density Monitoring & Accident Risk Prediction System

## Overview
An IoT-based traffic monitoring and accident risk prediction system that collects real-time vehicle-distance measurements, estimates traffic density, and identifies potentially high-risk traffic conditions using machine learning.

The system integrates ESP32 and HC-SR04 ultrasonic sensors with a Flask REST API, Supabase database, Random Forest classification, Apache Spark processing, and Power BI visualization.

## Key Features

- **IoT-Based Data Collection:** Uses ESP32 and HC-SR04 ultrasonic sensors to collect vehicle-distance measurements.
- **Traffic Density Estimation:** Processes sensor measurements to estimate traffic density levels.
- **REST API Integration:** Flask API hosted on Render receives traffic parameters over HTTPS through JSON requests.
- **Cloud Database:** Stores traffic monitoring records in Supabase.
- **Accident Risk Prediction:** Implements a Random Forest model in R using traffic density, average speed, and weather conditions to classify accident risk levels.
- **Distributed Data Processing:** Uses Apache Spark for dataset partitioning, filtering, and identifying high-risk traffic areas.
- **Data Visualization:** Power BI dashboard for visualizing traffic patterns and accident risk levels.

## System Architecture

1. **Data Collection:** ESP32 and HC-SR04 sensor collect vehicle-distance measurements.
2. **API Communication:** Sensor data and traffic parameters are transmitted to a Flask REST API over HTTPS.
3. **Data Storage:** Incoming traffic records are stored in Supabase.
4. **Risk Classification:** Random Forest model analyzes traffic density, average speed, and weather conditions.
5. **Big Data Processing:** Apache Spark processes and filters traffic datasets to identify high-risk areas.
6. **Visualization:** Power BI presents traffic density and accident risk insights through dashboards.

## Technology Stack

| Component | Technology |
|---|---|
| Microcontroller | ESP32 |
| Distance Sensor | HC-SR04 Ultrasonic Sensor |
| Backend | Python, Flask |
| API Hosting | Render |
| Database | Supabase |
| Machine Learning | Random Forest, R |
| Data Processing | Apache Spark |
| Visualization | Power BI |
| Communication | REST API, HTTPS, JSON |

## Project Objectives

- Monitor traffic conditions using IoT-based sensor measurements.
- Estimate traffic density from collected vehicle-distance data.
- Analyze accident risk using machine learning.
- Process traffic datasets efficiently using distributed computing.
- Visualize traffic patterns and identify potentially high-risk areas.

## Future Enhancements

- Integration of multiple sensor nodes for wider road coverage.
- Real-time traffic monitoring across multiple locations.
- Integration with live weather APIs.
- Automated alerts for high-risk traffic conditions.
- Improved prediction accuracy using larger real-world datasets.



