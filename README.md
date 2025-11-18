# 🚀 SFTP File Transfer Project using Docker + Paramiko

This project demonstrates how to set up a fully functional **SFTP server using Docker** and how to interact with it using **Python + Paramiko**.This repository showcases a complete **SFTP** workflow environment built using:

- A Docker-based SFTP server

- Python + Paramiko for client-side operations

- A Jupyter Notebook that demonstrates file uploads, downloads, listings, and deletions

The project simulates a real-world ETL scenario where files are securely exchanged between systems. This serves as an excellent hands-on project for data engineering, ETL workflows.

It includes all core SFTP operations:

- Connect to SFTP  
- List remote files  
- Download files  
- Upload files  
- Delete files  
- Close the connection  

This project is perfect for **learning**, **interview preparation**, and showcasing **real-world data engineering workflows**.

---

## 📌 Features

- 🔐 Run a secure SFTP server using Docker  
- 📂 Mount local folders to the SFTP container  
- 🐍 Use Python (Paramiko) to:
  - List files  
  - Upload files  
  - Download files  
  - Delete files  
- 📓 Includes a clean, step-by-step Jupyter Notebook  
- 🧩 Extensible for more advanced workflows:
  - Download all files  
  - Automated uploads  
  - Folder cleanup  
  - Airflow scheduling  
  - SFTP → S3 pipeline  

---

## 🛠️ Prerequisites

Before running this project, ensure you have:

### Required:
- **Docker**
- **Python 3.8+**
- **pip**
- **paramiko** (`pip install paramiko`)
- **Jupyter Notebook** (optional)

### Optional:
- AWS CLI (for SFTP → S3 pipeline extension)
- Apache Airflow (for scheduling extension)

---

## 🐳 Setting Up the SFTP Server with Docker

Run the following command in Terminal:

```bash
docker run \
  -v /Users/rupa/Desktop/sftp_folder:/home/foo/upload \
  -p 2222:22 -d atmoz/sftp \
  foo:pass:1001





📂 Project Structure

sftp-project/
│
├── sftp.ipynb                # Jupyter Notebook with full SFTP workflow
├── README.md                 # Project documentation
├── requirements.txt          # Python dependencies (optional)
│
├── docker/
│   └── sftp_setup.txt        # Docker command used to start SFTP server
│
├── local_data/
│   ├── downloads/            # Files downloaded from SFTP
│   └── uploads/              # Files you want to upload
│
└── sftp_folder/              # Local folder mapped to Docker SFTP
