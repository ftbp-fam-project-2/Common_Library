### README_RFID-App-Requirements.md

# RFID Application Requirements

## Overview

This document outlines the fundamental requirements for building a cross-platform RFID application capable of communicating with an RFID reader via a serial port. The application is designed to connect to the RFID reader, scan for RFID tags, and export the tag data into an Excel file on the mobile device. Regardless of the technology used for development (Flutter, Xamarin, Kotlin, or Native Android), this guide provides the core functional and non-functional requirements to ensure consistency and functionality across all platforms.

## Application Design

The application will have a simple and intuitive user interface comprising two screens:

1. **Connection Screen**: Defines the baud rate and establishes a connection to the RFID reader.
2. **Operation Screen**: Provides options to scan RFID tags and export the data to an Excel sheet.

## Functional Requirements

### 1. Serial Port Communication

- **Objective**: The app must communicate with the RFID reader using a serial port.
- **Details**:
  - **Baud Rate**: The application should define the baud rate for the RFID reader communication. 
  - **Serial Port**: The specific serial port `/dev/ttyHSL50` will be used for this communication.
- **Actions**:
  - Open and configure the serial port with the defined baud rate.
  - Handle serial port exceptions and errors gracefully.

### 2. Connection Screen

- **UI Elements**:
  - **Connect Button**: A button labeled "Connect".
- **Functionality**:
  - **Connection Status**: When the "Connect" button is pressed, the app attempts to establish a connection with the RFID reader.
  - **Status Display**: Display the connection status (e.g., "Connected" or "Failed to Connect") on the screen.
  - **Navigation**: If the connection is successful, navigate to the next screen with scan and export functionalities.

### 3. Operation Screen

- **UI Elements**:
  - **Scan Button**: A button labeled "Scan".
  - **Export Button**: A button labeled "Export".
- **Functionality**:
  - **Scan RFID Tags**:
    - When the "Scan" button is pressed, the app scans for surrounding RFID tags.
    - Display the scanned tag data on the screen in real-time.
  - **Export to Excel**:
    - When the "Export" button is pressed, the app exports the scanned RFID tag data to an Excel file.
    - **File Storage**: Save the Excel file locally on the mobile device.
    - **File Format**: The Excel file should include columns for tag IDs, timestamps, and other relevant data.



## Workflow

### 1. Connect to RFID Reader

1. Open the application.
2. On the **Connection Screen**, set the baud rate (if needed) and press the "Connect" button.
3. Display the connection status (e.g., "Connected" or "Failed to Connect").
4. Upon successful connection, navigate to the **Operation Screen**.

### 2. Scan and Export RFID Data

1. On the **Operation Screen**, press the "Scan" button to start scanning for RFID tags.
2. Display the detected tags in real-time on the screen.
3. Press the "Export" button to save the scanned tag data into an Excel file on the mobile device.

## Error Handling

- **Connection Errors**: Display an appropriate error message if the connection to the RFID reader fails.
- **Scan Failures**: If no tags are detected, provide feedback to the user.
- **Export Issues**: Handle file access errors gracefully and notify the user if the export fails.

## Permissions

The application must request the following permissions:

- **File Storage**: To write the exported Excel file to the device storage.
- **Serial Port Access**: To communicate with the RFID reader via the serial port.

## Security

- Ensure that sensitive operations, such as file writing and serial communication, are secured to prevent unauthorized access.

