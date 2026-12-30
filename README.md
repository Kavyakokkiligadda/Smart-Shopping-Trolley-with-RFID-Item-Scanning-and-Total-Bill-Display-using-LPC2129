Smart Shopping Trolley Using RFID and LPC2129

Project Description

The Smart Shopping Trolley is an embedded systems project developed using the LPC2129 microcontroller and RFID technology. The main aim of this project is to make shopping easier, faster, and more convenient by automatically identifying products and calculating the total bill.

In this project, an EM-18 RFID reader is used to scan RFID tags attached to products. Each product has a unique RFID tag ID. When a product is scanned, the RFID reader sends its ID to the LPC2129 microcontroller through UART communication.

The microcontroller identifies the product based on its RFID ID and retrieves its corresponding price. The product details and updated total bill are displayed on a 16×2 LCD display.

Objectives

To automate the shopping and billing process.

To identify products using RFID technology.

To calculate the total bill automatically.

To display product details and total amount on an LCD.

To reduce manual billing time and errors.

Components Used

LPC2129 Microcontroller Development Board

EM-18 RFID Reader

RFID Tags

16×2 LCD Display

Power Supply

Connecting Wires

Software Requirements

Embedded C

Keil µVision IDE

Flash Magic

LPC2129 Microcontroller Support

Working Principle

The customer scans the RFID tag attached to a product using the EM-18 RFID reader.

The RFID reader reads the unique tag ID.

The tag ID is transmitted to the LPC2129 microcontroller through UART communication.

The microcontroller compares the received ID with predefined RFID IDs.

The corresponding product name and price are identified.

The product details are displayed on the LCD.

The product price is added to the total bill.

The updated total amount is displayed on the LCD.

Project Structure

Smart-Shopping-Trolley/
│
├── main.c
├── lcd.h
├── delay.h
├── uart.h
├── rfid.h
├── Makefile
│
├── Circuit_Diagram/
│
├── Images/
│
└── README.md
