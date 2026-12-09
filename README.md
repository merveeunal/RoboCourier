# RoboCourier

## Project Overview

RoboCourier is a small robot designed to carry parts from a loading point called HOME to one of four warehouse workstations, A, B, C, or D. After the package is unloaded and delivery is confirmed, the robot will return to HOME.

## How It Will Work

The robot will use an STM32F103C8T6 Blue Pill, with firmware written in C using CMSIS. The user will send the station ID and its approximate coordinates from an Android phone. The HC-05 Bluetooth module will pass the command to the STM32 over UART.

The robot will detect obstacles as it moves and use A* to find the shortest available route on its current map. If an obstacle blocks the route, it will update the map and calculate a new path. Each station will have a different reflective marker so the robot can confirm the destination and adjust its final approach if the station has moved slightly.

## Current Status

The proposal, block diagram, and initial STM32 pin assignments are ready. Our first hardware test will check whether the STM32 correctly receives a station command sent from the phone.
