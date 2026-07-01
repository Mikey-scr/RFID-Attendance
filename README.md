# RFID Attendance System with Smart Excel Integration

An RFID-based Attendance Management System using Arduino and PLX-DAQ Excel automation.  
This project automatically records attendance into Microsoft Excel in real time using RFID card scanning and macro-enabled spreadsheet integration.

---

## Features

- RFID Card Based Attendance
- Real-Time Excel Logging
- PLX-DAQ Smart XLSM Integration
- Automatic Date & Time Entry
- Macro Enabled Attendance Sheet
- Simple Plug-and-Play Setup
- Serial Communication between Arduino and Excel
- Fast and Lightweight System

---

## Technologies Used

- Arduino UNO / NodeMCU
- RFID Reader (MFRC522)
- Microsoft Excel
- PLX-DAQ v2
- Embedded C / Arduino IDE
- Serial Communication

---

## Project Structure

```bash
RFID/
│
├── RFIDreader/
│   └── RFIDreader.ino
│
├── excelconnect/
│   └── excelconnect.ino
│
└── PLX-DAQ-v2.11.xlsm

```

Hardware Requirements
Arduino UNO
MFRC522 RFID Module
RFID Tags / Cards
USB Cable
Windows PC with Microsoft Excel
Software Requirements
Arduino IDE
PLX-DAQ v2
Microsoft Excel with Macros Enabled
How It Works
RFID card is scanned using the MFRC522 module.
Arduino reads the UID of the card.
Data is sent through Serial Communication.
PLX-DAQ receives the data in Excel.
Attendance is automatically updated with:
Student ID
Date
Time
Attendance Status
Setup Instructions
1. Upload Arduino Code

Open the .ino files using Arduino IDE and upload them to your board.

2. Connect RFID Module

Typical MFRC522 Connections:

| RFID Pin | Arduino UNO |
| -------- | ----------- |
| SDA      | D10         |
| SCK      | D13         |
| MOSI     | D11         |
| MISO     | D12         |
| RST      | D9          |
| GND      | GND         |
| 3.3V     | 3.3V        |

3. Open Excel File

Open:

PLX-DAQ-v2.11.xlsm

Enable Macros when prompted.

4. Start PLX-DAQ
Select correct COM Port
Set Baud Rate
Click Connect

Now attendance data will be logged automatically.

Future Improvements
Database Integration
Web Dashboard
Cloud Sync
Face Recognition Support
Student Management Panel
Author

Pavithran VR
Cyber Security Student | Embedded Systems Enthusiast

License

This project is open-source and available under the MIT License.
