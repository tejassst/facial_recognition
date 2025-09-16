# Facial Recognition Attendance System

A Python-based attendance system that uses facial recognition to automatically mark attendance of registered individuals through a webcam feed.

## Features

- Real-time face detection and recognition
- Automatic attendance logging with timestamps
- CSV-based attendance records
- Support for multiple registered faces
- Live webcam feed with face detection visualization

## Requirements

- Python 3.x
- OpenCV (cv2)
- face_recognition
- numpy

## Project Structure

- `AttendenceProject.py` - Main application file
- `imagesAttendance/` - Directory containing reference images of registered individuals
- `Attendence.csv` - CSV file storing attendance records

## Usage

1. Add face images of individuals to the `imagesAttendance` directory
2. Run the program:
   ```
   python AttendenceProject.py
   ```
3. The system will automatically detect faces through webcam and mark attendance

## How it Works

The system loads reference images from the `imagesAttendance` directory, encodes the faces, and then uses the webcam to detect and compare faces in real-time. When a match is found, it logs the attendance with a timestamp in the CSV file.