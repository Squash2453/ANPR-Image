# Automatic Number Plate Recognition (ANPR) System

## Overview

This project implements an **Automatic Number Plate Recognition (ANPR)** system using **YOLOv8**, **OpenCV**, and **EasyOCR**. The system detects vehicle license plates from images, extracts the registration number using Optical Character Recognition (OCR), and retrieves corresponding owner details from a vehicle database.

The project demonstrates a complete ANPR pipeline, including:

* License plate detection
* License plate extraction
* Text recognition (OCR)
* Data cleaning and formatting
* Vehicle information retrieval from a database

---

## Features

* Detects license plates from vehicle images using a custom-trained YOLOv8 model.
* Crops the detected license plate region.
* Extracts registration numbers using EasyOCR.
* Cleans OCR output using regular expressions.
* Searches a vehicle database for matching registration numbers.
* Displays owner details if a match is found.

---

## Technologies Used

| Technology               | Purpose                           |
| ------------------------ | --------------------------------- |
| Python                   | Programming Language              |
| YOLOv8 (Ultralytics)     | License Plate Detection           |
| OpenCV                   | Image Processing                  |
| EasyOCR                  | Optical Character Recognition     |
| Pandas                   | Data Handling and Database Lookup |
| Regular Expressions (re) | OCR Text Cleaning                 |

---

## Project Workflow

### 1. Vehicle Image Input

A vehicle image is provided as input.

### 2. License Plate Detection

A custom-trained YOLOv8 model detects the license plate location within the image.

### 3. Plate Cropping

The detected bounding box coordinates are used to crop the license plate region from the original image.

### 4. OCR Processing

The cropped license plate image is passed to EasyOCR to extract the registration number.

Example OCR Output:

TN 99F2378

### 5. Text Cleaning

Special characters and spaces are removed using regular expressions.

Example:

Before:
TN 99F2378

After:
TN99F2378

### 6. Database Lookup

The cleaned registration number is compared against records stored in a CSV file.

### 7. Owner Information Retrieval

If a matching record exists, the owner details are displayed.

Example Output:

Registration Number: TN99F2378
Owner Name: Bilal
House Name: Hill Side
Place: Chennai
Phone Number: 9887766554

---

## Project Structure

```
ANPR_Project/
│
├── best (3).pt                # Trained YOLOv8 model
├── vehicle_data_new.csv       # Vehicle database
├── images/
│   └── Cars73.png             # Sample input image
│
├── anpr.ipynb                 # Jupyter Notebook
├── requirements.txt
└── README.md
```

---

## Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/ANPR_Project.git
cd ANPR_Project
```

### Install Dependencies

```bash
pip install ultralytics
pip install easyocr
pip install opencv-python
pip install pandas
```

Or install all requirements:

```bash
pip install -r requirements.txt
```

---

## Usage

### Run the Notebook

Open Jupyter Notebook:

```bash
jupyter notebook
```

Run all cells in:

```bash
anpr.ipynb
```

### Input

Provide a vehicle image:

```python
source = "images/Cars73.png"
```

### Output

Detected License Plate:

```text
TN99F2378
```

Owner Details:

```text
Owner Details Found:

Registration_Number : TN99F2378
Owner_Name          : Bilal
House_Name          : Hill Side
Place               : Chennai
Phone_Number        : 9887766554
```

---

## Sample Pipeline

```
Vehicle Image
      │
      ▼
YOLOv8 License Plate Detection
      │
      ▼
Plate Cropping
      │
      ▼
EasyOCR Text Extraction
      │
      ▼
Text Cleaning
      │
      ▼
Database Lookup
      │
      ▼
Owner Information Display
```

---

## Future Enhancements

* Real-time ANPR using CCTV/IP camera streams.
* Support for video processing.
* Multiple vehicle detection in a single frame.
* Improved OCR accuracy through image preprocessing.
* Integration with a SQL database.
* Web application deployment using Flask or Streamlit.
* Vehicle entry/exit logging system.

---

## Applications

* Smart Parking Systems
* Toll Collection Systems
* Traffic Monitoring
* Vehicle Access Control
* Law Enforcement and Security Surveillance

---

## Author

**Shibili**

Automatic Number Plate Recognition (ANPR) using YOLOv8, EasyOCR, OpenCV, and Python.
