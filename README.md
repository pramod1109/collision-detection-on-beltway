# Warehouse Conveyor Anomaly Detection — CV Quality Control

This project implements an Intelligent IoT (IIoT) monitoring system designed to identify package anomalies on a high-speed conveyor belt. It bridges the gap between raw computer vision and operational workflow improvements.

## 🚀 Key Features
* **Real-time Detection:** Uses a fine-tuned **YOLOv8** model to classify packages as 'Normal', 'Misaligned', or 'Damaged'.
* **IIoT Integration:** Simulates a real-time operator dashboard with confidence-score overlays.
* **Memory-Efficient Logging:** Implements a line-by-line telemetry logger designed to handle high-volume data (conceptually scalable to 20GB+ logs).
* **Anomaly Logic:** Custom geometric checks for package orientation and alignment.

## 🛠 Tech Stack
* **Core:** Python, OpenCV, YOLOv8 (Ultralytics)
* **Visualization:** Matplotlib (Development), FastAPI (Production Concept)
* **Environment:** Google Colab / Linux Edge Compute

## 🧠 Engineering Solutions

### 1. Latency & Performance
To minimize inference latency, the project utilizes the **YOLOv8 Nano** architecture. During development in Colab, inference speed was benchmarked to ensure compatibility with real-world conveyor speeds (approx. 30-60 FPS).

### 2. Large-Scale Data Handling (20GB Log Logic)
Standard `.read()` operations fail on large datasets. This system uses a **Streaming Append** strategy:
* Telemetry is written using a non-blocking append mode.
* The memory footprint remains constant regardless of the log file size.

### 3. Error Handling & Robustness
* **Path Management:** Uses dynamic path resolving to prevent `FileNotFoundError` across different environments (Colab/Local/Cloud).
* **Fallback Mechanism:** Automatically reverts to base weights if custom fine-tuned weights are missing, ensuring system uptime.
