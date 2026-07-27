# PCBs

This repository contains the PCB designs used in our EEG and Metamers experiments, along with the shared bill of materials.

## generalPassiveEEG

A simple interface board that connects 8 passive EEG electrodes to a g.tec g.USBamp amplifier.

| PCB Design | Front 3D Render | Back 3D Render |
|---|---|---|
| ![PCB Design](generalPassiveEEG/PCB.png) | ![Front 3D](generalPassiveEEG/front3d.png) | ![Back 3D](generalPassiveEEG/back3d.png) |

## revision

This is the revised PCB for the Metamers project, supporting the visual stimulator used in our experiments. It is a more involved design that builds around a microcontroller and is intended as a general-purpose device: it supports 4 digital inputs, 4 digital outputs (for EEG synchronization), 4 analog-to-digital converter channels, and up to 2 two-wire (I2C) interfaces.

The goal of this design is to let the Metamers study grow over time, making it easier for experimenters to add new hardware without having to redesign the PCB.

| PCB Design | Front 3D Render | Back 3D Render |
|---|---|---|
| ![PCB Design](revision/PCBKicad.png) | ![Front 3D](revision/front3d.png) | ![Back 3D](revision/back3d.png) |

## listParts

Spreadsheet with the parts list needed to build both PCBs.
