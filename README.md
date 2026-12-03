# MULTI-OUTPUT POWER SUPPLY
### Electronic Design, PCB Development and Mechanical Design

<p align="center">
  **PROJECT 1 – POWER SUPPLY**
  
  Electronic Engineering Project  
  Universidad Tecnológica de Pereira (UTP)
</p>

---

## 1. Project Overview

The Multi-Output Power Supply is an electronic design project focused on developing a power supply capable of providing multiple regulated DC voltage levels for electronic applications and laboratory use.

The proposed system receives a 115 V AC input and uses a transformer to reduce the voltage to approximately 18 V AC. This voltage is subsequently rectified and filtered to obtain a DC voltage bus of approximately 24 V DC, which supplies the different DC-DC regulation stages.

The design integrates five output voltage levels, including fixed positive outputs, an adjustable positive output and a negative output.

The project also includes the complete electronic schematic design, PCB layout development in Altium Designer, component selection and a mechanical enclosure modeled in Autodesk Fusion 360.

**The project is presented as an electronic design proposal. The PCB has not been manufactured, and the system has not undergone physical or experimental validation.**

## 2. Project Objectives

### General Objective

To design a multi-output power supply that integrates AC-DC conversion and DC-DC regulation stages to provide different DC voltage levels for electronic applications.

### Specific Objectives

- Design the AC-DC conversion stage, including voltage transformation, rectification and filtering.
- Develop the DC-DC regulation circuits for the required output voltage levels.
- Design the electronic schematic and PCB layout using Altium Designer.
- Select and document the electronic components required for the proposed design.
- Develop a mechanical enclosure using Autodesk Fusion 360.
- Prepare the technical documentation and user manual for the proposed system.

## 3. System Architecture

The power supply is organized into three main functional blocks:

### 3.1 AC-DC Conversion Stage

The input stage is designed around a 115 V AC primary supply and a transformer with an 18 V AC secondary output.

The secondary voltage is rectified using a bridge rectifier and filtered through electrolytic capacitors, generating a DC bus of approximately 24 V DC for the subsequent regulation stages.

### 3.2 DC-DC Regulation Stages

The DC bus supplies different regulation circuits designed to provide the required output voltages.

These stages include fixed positive voltage regulators, an adjustable positive voltage regulator and a negative voltage regulator.

### 3.3 External Connections

The external connection stage provides the output terminals and user interface connections contemplated in the design, allowing the identification and use of the different voltage outputs.

## 4. Electrical Specifications

The proposed output specifications are:

| Output | Voltage | Maximum Design Current |
|:---:|:---:|:---:|
| 1 | +12 V DC | 5 A |
| 2 | +5 V DC | 5 A |
| 3 | +3.3 V DC | 3 A |
| 4 | +1.25 V to +15 V DC | 3 A |
| 5 | -12 V DC | 1 A |

*These values correspond to the design specifications. They have not been experimentally verified, and simultaneous operation at all maximum current ratings has not been established.*

## 5. Electronic Design

The electronic design was developed in **Altium Designer**, using a hierarchical schematic structure to organize the different functional stages.

The project includes the following schematic documents:

- `000_Hierarchical.SchDoc`: Main hierarchical organization of the electronic design.
- `100_AC-DC.SchDoc`: AC-DC conversion, rectification and filtering stage.
- `200_DC-DC.SchDoc`: DC-DC voltage regulation circuits.
- `300_Externals.SchDoc`: External terminals and output connections.

The project also includes a Bill of Materials (BOM), containing the component references and selected part information.

## 6. PCB Design

The printed circuit board was developed in Altium Designer, integrating the components and connections corresponding to the proposed power supply.

### Board Specifications

| Parameter | Design Specification |
|---|---|
| Board dimensions | 180.467 mm × 123.571 mm |
| Number of layers | 2 |
| Base material | FR-4 |
| Board thickness | 1.6 mm |
| Copper thickness | 1 oz |
| Solder mask | Red |
| Silkscreen | White |
| Surface finish | Lead-Free HASL |
| Components | 96 |

**PCB project file:** `Main_PCB_V1R0_DDMMYY.PcbDoc`

The PCB is a design deliverable and has not been physically manufactured.

## 7. Mechanical Design

The mechanical enclosure was modeled using **Autodesk Fusion 360**.

The proposed enclosure considers the physical arrangement of the electronic board and the external components required for user interaction.

The mechanical proposal includes:

- Enclosure structure and cover.
- Front panel with output terminals.
- Adjustable voltage control.
- Voltage display.
- Power switch.
- Rear AC input connector.
- Ventilation openings.

The mechanical model represents the proposed physical configuration of the power supply.

## 8. Development Tools

| Software / Tool | Application |
|---|---|
| Altium Designer | Electronic schematic and PCB design |
| Autodesk Fusion 360 | Mechanical enclosure modeling |
| Git | Version control |
| GitHub | Project repository and documentation |
| Overleaf | User manual preparation |

## 9. Repository Structure

The repository is organized into two main directories:

- **DOCUMENTACIÓN:** Technical specifications, requirements, diagrams, component documentation and user manual.
- **PCB:** Electronic design files, schematic documents, PCB layout and associated Altium project resources.

The documentation directory includes the project specifications, functional and non-functional requirements, design constraints, system diagrams and the user manual.

## 10. User Documentation

The user manual provides a detailed description of the proposed power supply, including its architecture, conversion and regulation stages, PCB design, mechanical enclosure, external connections and safety considerations.

**[Access the User Manual – PDF](DOCUMENTACIÓN/Manual_Usuario_Fuente_Multisalida/Manual_Usuario_Fuente_Multisalida.pdf)**

## 11. Project Status

| Development Activity | Status |
|---|---|
| System architecture | Completed |
| Electronic schematic design | Completed |
| Component selection | Completed |
| PCB layout design | Completed |
| Mechanical enclosure modeling | Completed |
| Technical documentation | Completed |
| User manual | Completed |
| PCB manufacturing | Not performed |
| Hardware assembly | Not performed |
| Experimental validation | Pending |

---

## 12. Project Information

**Project:** Project 1 – Multi-Output Power Supply  
**Institution:** Universidad Tecnológica de Pereira (UTP)  
**Repository:** `Project_1_Power_Supply`  
**Main design software:** Altium Designer and Autodesk Fusion 360

---

*This repository documents the electronic and mechanical design of the proposed multi-output power supply.*
