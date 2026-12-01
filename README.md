# smart-dual-pump-water-transfer-system
PLC-based dual-pump water transfer system featuring automatic pump alternation, fault failover, equipment protection, SCADA visualization, and Modbus TCP integration.
Smart Dual-Pump Water Transfer System

Industrial Automation | PLC Programming | HMI/SCADA | Process Simulation

Project Overview

A PLC-based industrial automation project designed to simulate intelligent water transfer between two tanks using a dual-pump duty/standby configuration.

The system integrates automatic control, fault management, equipment protection, and real-time SCADA visualization through Modbus TCP communication.

Key Features

* Manual and automatic pump operation
* Automatic pump alternation
* Automatic failover to the standby pump
* Dry-run protection
* Motor overload protection
* Flow failure detection using TON timers
* Pump command interlocking
* Alarm management and fault reset
* Prevention of unintended restart
* Dynamic water-level simulation
* Automatic and manual sensor selection
* Simulation reset functionality

Technologies Used

Technology	Application
OpenPLC Editor	PLC programming
OpenPLC Runtime	Control logic execution
FUXA SCADA	HMI and process visualization
Ladder Diagram (LD)	IEC 61131-3 programming
Modbus TCP	Industrial communication

System Specifications

* 53 Ladder Logic rungs
* 65 PLC variables
* 20 ms PLC cycle time
* 1000 ms SCADA polling interval
* 19 functional test scenarios completed during development

Automatic Level Control

Parameter	Design Threshold
Source tank low level	10%
Destination tank low level	20%
Destination tank high level	80%
Flow failure timeout	5 seconds

System Architecture

Operator → FUXA SCADA ↔ Modbus TCP ↔ OpenPLC Runtime ↔ Simulated Process

Project Documentation

The engineering report covers system architecture, control philosophy, PLC programming, Modbus address mapping, fault handling, SCADA visualization, and functional test results.

Repository Structure

* PLC — OpenPLC project files
* SCADA — FUXA project files
* Documentation — Engineering report
* Screenshots — Operating conditions and fault scenarios
* README.md — Project overview

Project Status

Core control logic and SCADA integration implemented. Functional testing completed across development stages. Final verification of the automatic filling stop threshold is done.

Skills Demonstrated

PLC Programming · Ladder Logic · Industrial Automation · HMI/SCADA Development · Modbus TCP · Process Simulation · Troubleshooting · Functional Testing

Project Scope

This project was developed as a personal engineering portfolio project in a software-based simulation environment. No physical industrial equipment was used.
## SCADA Visualization

### Initial System Condition
![Initial State](01_initial_state.png)

### Pump 2 Operation
![Pump 2](02_pump2_water_transfer.png)

### Pump 1 Operation
![Pump 1](03_pump1_water_transfer.png)

### Automatic Failover
![Failover](04_overload_failover.png)

### Dry Run Protection
![Protection](05_dry_run_protection.png)

### Restart Prevention
![Restart Prevention](06_restart_prevention.png)

### Simulation Reset
![Simulation Reset](07_simulation_reset.png)
## Engineering Documentation

## Project Status

Completed and functionally tested in a software-based simulation environment.

- 53 Ladder Logic rungs
- 65 PLC variables
- 19 successful functional test scenarios during development
- Final automatic filling stop verified at 80%
- Source tank remaining level: 20%
- Automatic waiting mode verified
- PLC and SCADA communication verified

Final regression testing was selective. Physical commissioning and industrial safety certification are outside the project scope.
## Project Demonstration

Watch the system in operation, including automatic water transfer, filling stop at 80%, pump alternation, fault failover, dry-run protection, and simulation reset.
[Download and Watch the Project Demonstration Video](./Smart_Dual_Pump_Portfolio_Demo.mov?raw=true)
## PLC Source Code

[View or Download PLCopen XML Source Code](./smart_Dual_pump_control.xml)
## SCADA Project Files

The FUXA SCADA project includes the HMI layout, Modbus TCP configuration, tag mapping, control buttons, and system status indicators.

[Download FUXA SCADA Project](./Smart_Dual_Pump_SCADA_Corrected.json)

The final configuration was statically reviewed. Runtime validation after the final HMI corrections is pending.
## Engineering Documentation

## Engineering Documentation

[Download the Full Engineering Report (PDF)](./Smart_Dual_Pump_Engineering_Report%202.pdf)
