# railway-track-ai
AI-powered railway track crack detection and monitoring system using YOLO, Firebase Realtime Database, and a web-based analytics dashboard.

## System Architecture

![Railway Track AI Architecture](architecture.png)

## Project Overview

Railway Track AI is an AI-powered railway track monitoring system designed to detect track cracks and support early identification of potential railway infrastructure defects.

The system combines AI-based crack detection, JSON-based detection data, Firebase Realtime Database, and a web-based analytics dashboard to create a connected monitoring workflow.

## Problem Statement

Railway track cracks and structural defects can develop over time and may pose serious safety risks if they are not identified early. Manual inspection can be time-consuming and may not provide continuous monitoring.

This project aims to support railway inspection by using an AI-based vision system to identify track cracks and transmit the resulting detection information to a cloud database for monitoring and analysis.

## Technologies Used

- **Python** – AI/ML processing and detection pipeline
- **YOLO** – Railway track crack detection
- **Firebase Realtime Database** – Cloud storage and real-time detection data management
- **JSON** – Lightweight detection data exchange
- **Web Technologies** – Monitoring and analytics dashboard
- **GitHub** – Source code and project documentation

## How the System Works

1. **Image Capture** – A camera-based inspection setup captures images of the railway track.
2. **AI Detection** – The YOLO-based vision system analyzes the captured images to identify potential track cracks.
3. **Detection Data Generation** – Detection results are converted into lightweight JSON data containing information such as detection ID, confidence, location, and timestamp.
4. **Firebase Storage** – Detection data is stored in Firebase Realtime Database under the `Detections` node.
5. **Dashboard Monitoring** – The web-based dashboard retrieves the detection information for monitoring and analysis.
6. **Future Railway Deployment** – The system can be extended with GPS integration to associate detected defects with their physical railway location.
