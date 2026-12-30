RFID-Based Employee Attendance System Using LPC2129

  Project Overview

An RFID-based employee attendance management system developed
using Embedded C and the LPC2129 ARM7 microcontroller.

The system identifies employees using RFID cards, manages
IN and OUT attendance, retrieves real-time information from
the DS3231M RTC and communicates with a Linux-based computer
through UART serial communication.

 Features

- RFID-based employee identification
- Automatic IN and OUT attendance management
- Real-time date and time using DS3231M RTC
- Interrupt-driven UART communication
- Unauthorized card detection
- LED indication for invalid cards
- Linux-based employee database integration
- Register-level peripheral programming

  Hardware Requirements

| Component | Purpose |
|-----------|---------|
| LPC2129 (ARM7) | Main microcontroller |
| EM-18 RFID Reader | RFID card identification |
| DS3231M RTC | Real-time date and time |
| RFID Cards | Employee identification |
| USB-to-Serial Adapter | Linux PC communication |
| LED | Unauthorized access indication |

 Software Requirements

- Embedded C
- C Programming
- Keil µVision
- Flash Magic
- Linux Operating System
- GCC Compiler

 Communication Protocols

| Protocol | Application |
|----------|-------------|
| UART | RFID reader and PC communication |
| I2C | RTC communication |
| GPIO | LED interfacing |

 Hardware Pin Configuration

| Peripheral | LPC2129 Pin |
|------------|-------------|
| EM-18 TX | P0.1 (RXD0) |
| UART0 TXD | P0.0 |
| RTC SCL | P0.2 |
| RTC SDA | P0.3 |

 System Architecture

    EM-18 RFID Reader
            |
            | UART
            v
    LPC2129 ARM7 Microcontroller
            |
            +--- I2C ---- DS3231M RTC
            |
            +--- GPIO --- LED Indicator
            |
            +--- UART --- Linux PC

 Working Principle

1. Initialize UART, I2C, GPIO and interrupts.
2. Read the current date and time from the RTC.
3. Wait for an RFID card to be scanned.
4. Receive the RFID card ID using UART interrupts.
5. Verify the received card ID.
6. Mark attendance as IN or OUT for authorized cards.
7. Indicate unauthorized cards using an LED.
8. Transfer attendance information to the Linux PC.
9. Retrieve employee details from the database.

  Project File Structure

| File | Description |
|------|-------------|
| main.c | Main application logic |
| header.h | Function declarations and macros |
| delay.c | Delay functions |
| i2c_d.c | I2C communication driver |
| rtc.c | RTC interfacing functions |
| uart0_driver (1).c | UART0 communication driver |
| uart0_int.c | UART0 interrupt handling |
| linux.c | Linux serial communication |
| database.txt | Employee database |

 Getting Started

 Microcontroller

1. Clone or download this repository.
2. Create an LPC2129 project in Keil µVision.
3. Add the required firmware source files.
4. Configure the hardware connections.
5. Build the project and generate the HEX file.
6. Upload the HEX file using Flash Magic.
 
 Linux

Compile the Linux application using GCC.

    gcc linux.c -o attendance

Run the application.

    ./attendance

 Serial Port Configuration

- Serial Port: /dev/ttyUSB0
- Baud Rate: 9600
- Data Bits: 8
- Stop Bits: 1
- Parity: None

 Technical Concepts Implemented

- Embedded C Programming
- ARM7 Architecture
- Register-Level Programming
- Interrupt Service Routines (ISR)
- Vectored Interrupt Controller (VIC)
- UART Communication
- I2C Communication
- GPIO Programming
- Real-Time Clock Interfacing
- Linux Serial Port Programming
- File Handling
- Employee Data Management

 Future Enhancements

- Cloud-based attendance monitoring
- IoT integration
- Web-based attendance dashboard
- Biometric authentication
- EEPROM-based attendance storage
- Automated attendance report generation
- Support for additional employees

 Applications

- Educational institutions
- Employee attendance management
- Industrial attendance monitoring
- Laboratory entry monitoring

  Author

**Bharat Vilas Nalawade**

Electronics and Communication Engineering

Embedded Systems Trainee – Vector India, Bengaluru


