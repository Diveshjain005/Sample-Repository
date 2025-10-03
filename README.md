<!-- # Sample-Repository
This is a sample repository.
<br>
Author - Divesh Jain -->

# Network Analysis Dashboard - HPE

A real-time network monitoring dashboard that captures live packet data using `tshark`(a network protocol analyzer and command-line version of Wireshark), and computes important network metrics such as **Throughput**(*Inbound and Outbound Throughput*), **Latency**, **Packet Loss**, and **Jitter**  and displays them with **live-updating visualizations** through graphs and charts. The appliaction also includes a **raw data table** that shows packet-level details similar to Wireshark.

## 🚀 Features

- **Real-time Packet Capture** using `tshark` (Wireshark CLI)
- **Live Visualizations** 📊:
  - Throughput over Time
  - Protocol Distribution
  - Latency and Jitter tracking
  - Updates every 2 seconds for real-time insights
- **Two-tab UI**:
  - **Dashboard**: Interactive visualizaions and metrics
  - **Raw Data**: Details of the packet including Source IP Address, Destination IP Address and the Protocol

## 🛠️ Tech Stack

- **Frontend**: ReactJS
- **Backend**: Python
- **Packet Capture**: TShark 
- **Connectivity & Live Updations**: WebSockets  


## 📦 Requirements

Ensure the following are installed to run this application in your system:

- [Wireshark](https://www.wireshark.org/) (includes `tshark`)
- [Python](https://www.python.org/downloads/)
- [Node.js & npm](https://nodejs.org/)

## 📁 How to run the application in your system

### 1. Clone the repository:
```
git clone https://github.com/Avi-Maheshwari121/Network-Analysis-Dashboard-HPE.git

cd Network-Analysis-Dashboard-HPE
```

### 2. Backend Setup (Python):
```
cd Backend
pip install -r requirements.txt
python main.py
```

### 3. Frontend Setup (ReactJS):
```
cd Frontend
npm install
npm run dev
```

### 4. Launch the App:

Open your browser and go to:
```
http://localhost:5173
```

## 🖼️ User Interface Overview

### Dashboard Tab:
Displays real-time graphs and values of different network metrics:

- Throughput (inbound and outbound) chart<br>
- Protocol distribution pie chart<br>
- Latency and Jitter chart

### Raw Data Tab:
Displays packet-level data in a structured table view, including fields like:

- Packet No.
- Timestamp
- Source IP
- Destination IP
- Protocol
- Length
- Info

## 🙌 Acknowledgements

This project was developed as part of the **HPE CPP** Program.

## 👥 Team Members

- Arpit Khandelwal - https://github.com/arpitkh123
- Avi Maheshwari - https://github.com/Avi-Maheshwari121
- Divesh Jain - https://github.com/Diveshjain005
- Lakshya Gupta - https://github.com/lakshyagupta1335
- Madhur Kedia - https://github.com/madhurkedia