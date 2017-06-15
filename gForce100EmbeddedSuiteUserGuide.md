# gForce 100 Embedded Suite User Guide

June 15th, 2017

## Overview

This user guide is intended to help developers to understand how to adopt
gForce Embedded Suite to add gesture control to their design.

gForce 100 Embedded Suite includes one gForce 100 Armband and one gForceJoint
module. The gForce 100 Armband is a [BLE Peripheral](BLERoles) and sends
recognized gestures and orientation data in quaternions to the gForceJoint over
BLE. The gForceJoint is a [BLE Central(BLERoles) and acts as a bridge between
the gForce 100 Armband and target system to control.

The gForceJoint finds, pairs, connects and receives data from the gForce
Armband, and then parses and forwards the data thru a UART interface at a baud
rate of 115200 in an OYMotion defined packet format.

![gForce 100 Embedded Suite Block Diagram](images/gForce100EmbeddedSuiteBlockDiagram.jpg)

## gForce 100 Armband

Please refer to [gForce 100 User Guide](gForce100UserGuide) for detailed
information.

## gForceJoint

[BLERoles](https://docs.mbed.com/docs/ble-intros/en/latest/Introduction/BLEInDepth/)
