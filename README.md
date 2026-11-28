# Patient Health Monitoring and Data Storage System

An embedded patient-room monitoring project built around the **NXP LPC2129 (ARM7TDMI)** microcontroller. The patient-room unit collects sensor readings and transmits the values over **CAN bus**. A separate data-storage unit receives the CAN message, displays the readings through **UART**, and records them in an **I²C EEPROM**.

> **Note:** This is an academic embedded-systems project/prototype. The readings and SpO₂ calculation are not validated for medical diagnosis or clinical decisions.

## Project Overview

The project contains two firmware sections:

1. **Patient Room (Transmitter)** – reads the MAX30102 pulse-oximeter sensor and ADC channels, calculates an SpO₂ estimate, and sends packed sensor data using CAN.
2. **Data Storage Centre (Receiver)** – receives CAN data, extracts the temperature, light and oxygen fields, displays them over UART, and stores each record in EEPROM.

## Features

- MAX30102 sensor interface using I²C to obtain red and infrared samples.
- SpO₂ estimation using a 50-sample red/IR buffer.
- ADC readings from two channels for temperature and light-related measurements.
- CAN communication using message ID `0x234` and a configured bitrate of 125 kbps.
- UART serial output configured for 9600 baud.
- I²C EEPROM logging and record read-back.
- Separate transmitter and receiver firmware projects for the LPC2129.

## Hardware Components

| Component | Purpose |
|---|---|
| NXP LPC2129 microcontroller | Main controller in both units |
| MAX30102 module | Red/IR optical sensor data used for SpO₂ estimation |
| Temperature-sensing circuit | Analog input read through an ADC channel |
| LDR/light-sensing circuit | Analog input read through an ADC channel |
| CAN transceiver(s) | Physical CAN-bus interface between the two units |
| I²C EEPROM | Stores received measurement records |
| UART-to-USB/serial interface | Displays readings on a serial terminal |
| Power supply and connecting wires | Power and interconnections |

Check your actual circuit and board wiring for the exact sensor, EEPROM part number, CAN transceiver, ADC pin assignments, and supply requirements.

## Software and Tools

- Keil µVision
- ARM Compiler 5 (the supplied project files identify ARMCC V5.06 Update 7)
- LPC2129 device support and register definitions (`LPC21xx.H`)
- Embedded C and ARM assembly startup code
- Serial terminal software for UART output

## Repository Structure

The uploaded source files can be arranged in GitHub like this:

```text
Patient-Health-Monitoring/
├── README.md
├── Patient-Room/
│   ├── Patient Room.uvproj
│   ├── main_tx.c
│   ├── max.c
│   ├── spo2.c
│   ├── adc_driver.c
│   ├── can_driver.c
│   ├── uart_driver.c
│   ├── i2c_driver.c
│   ├── delay.c
│   ├── header.h
│   └── Startup.s
└── Data-Storage-Centre/
    ├── DATA STORAGE CENTRE.uvproj
    ├── main_rx.c
    ├── EEPROM.c
    ├── can_driver.c
    ├── uart_driver.c
    ├── i2c_driver.c
    ├── delay.c
    ├── header.h
    └── Startup.s
```

Keep a separate copy of shared driver files in each project folder if each Keil project is built independently. Include any additional Keil startup/device-support files required by your local installation.

## Working Principle

### 1. Patient Room – Transmitter

1. Initializes CAN, ADC, UART and I²C peripherals.
2. Initializes the MAX30102 sensor and the SpO₂ processing buffer.
3. Reads red and infrared samples from the MAX30102 FIFO.
4. Processes samples in groups of 50 to produce an SpO₂ estimate.
5. Reads the two ADC channels.
6. Packs the ADC and oxygen values into the CAN message data field.
7. Transmits the message with CAN identifier `0x234`.

### 2. Data Storage Centre – Receiver

1. Initializes CAN, I²C and UART.
2. Waits for a CAN message.
3. Checks that the received message is a data frame.
4. Extracts the two 10-bit ADC values and the 8-bit oxygen value from the first CAN data word.
5. Converts the ADC values into displayed temperature and light values using the formulas in the receiver firmware.
6. Prints the readings through UART.
7. Writes temperature, light and oxygen values to EEPROM.
8. Reads back and displays the stored EEPROM records after the receiver's configured collection loop finishes.

## CAN Data Format

The transmitter packs the values into `byteA` as follows:

| Bits | Field | Width |
|---|---|---:|
| 0–9 | First ADC reading | 10 bits |
| 10–19 | Second ADC reading | 10 bits |
| 20–27 | SpO₂ estimate | 8 bits |
| 28–31 | Unused in the current packing expression | 4 bits |

- CAN identifier: `0x234`
- Frame type: Data frame
- DLC configured by transmitter: 4 bytes
- CAN bitrate configured in the driver: 125 kbps

The receiver uses the first ADC field for its temperature conversion and the second ADC field for its light conversion. Confirm that the transmitter's ADC channel wiring matches those meanings in your hardware.

## EEPROM Record Format

The receiver stores each record as five bytes:

| Byte offset | Stored value |
|---:|---|
| 0 | Temperature value, low byte |
| 1 | Temperature value, high byte |
| 2 | Light value, low byte |
| 3 | Light value, high byte |
| 4 | Oxygen/SpO₂ value |

Temperature and light are multiplied by 100 before storage and divided by 100 when read back. The current source uses an EEPROM address counter that wraps to zero at 250; verify that this matches the capacity and page/write behavior of the EEPROM fitted to your board.

## Building the Projects

1. Install Keil µVision and the required LPC2129 device support.
2. Open `Patient Room.uvproj` for the transmitter firmware.
3. Check that all required `.c`, `.h`, and startup files are included in the project.
4. Build the transmitter project and resolve any toolchain or device-pack configuration issues.
5. Open `DATA STORAGE CENTRE.uvproj` for the receiver firmware.
6. Check its source-file list and build the receiver project.
7. Program the transmitter and receiver boards with their respective firmware.
8. Connect the CAN bus, common ground, power, sensors, EEPROM and UART interface according to your circuit.
9. Open a serial terminal at **9600 baud** and observe the output.

The supplied project files target the LPC2129 and identify a 12 MHz input clock. Confirm your actual board clock and Keil configuration before programming.

## Expected Output

The transmitter's UART output includes the patient-room heading and periodic red, IR and SpO₂ values.

The receiver's UART output displays a patient-data heading followed by:

```text
PATIENT DATA MONITOR
Patient data
Temp : ...
Light : ...
Oxygen : ...
```

After the receiver's collection loop completes, it prints the EEPROM records.

Actual values depend on the sensors, analog front-end, calibration, wiring and firmware configuration.

## Important Implementation Notes

- The receiver firmware currently processes a fixed number of received CAN data frames before reading all logged records.
- The receiver's EEPROM logging routine writes five bytes per record and wraps its address counter at 250. Check the EEPROM's actual capacity and write-cycle/page constraints.
- The SpO₂ routine in the supplied source is a simple estimation formula. It is not a medically validated algorithm and should not be used as a clinical measurement.
- The temperature conversion and ADC scaling should be checked against the actual analog sensor circuit and calibration.
- Add error handling/timeouts for peripheral waits before using the firmware in a more robust application.

## Future Improvements

- Add sensor validation and calibration.
- Add CAN receive/transmit error handling and communication timeouts.
- Add EEPROM record indexing so stored records can be recovered reliably after reset.
- Add timestamps and patient/device identifiers if required by the project.
- Improve the SpO₂ algorithm and validate it against an appropriate reference device.
- Add a display or PC dashboard for monitoring historical readings.

## Author

**Your Name:** Add your name here  
**Project:** Patient Health Monitoring and Data Storage System  
**Platform:** LPC2129 – ARM7TDMI  
**IDE:** Keil µVision

## License

Add a license before making this repository public. If you do not intend to grant reuse permissions, you can leave the repository without a license.
