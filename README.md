# AIRSHIELD-v2
AirShield 2.0 is a distributed digital twin platform for industrial safety. It simulates gas dynamics, sensor behavior, and LoRa network performance in real time. Independent node processes and dual-domain ML classify hazards, sensor faults, congestion, and jamming using a synchronized simulation clock and live dashboard.
AirShield 2.0

AirShield 2.0 is a distributed cyber-physical digital twin platform for industrial safety and network resilience analysis. It simulates environmental hazards, sensor behavior, and LoRa network dynamics in real time using a deterministic, multi-process architecture.

Overview

The system models both physical and network domains:

Gas dispersion and accumulation

Sensor noise, drift, and malfunction

LoRa time-on-air, path loss, and collisions

Capture effect and duty cycle constraints

Environmental and network anomaly classification

It supports synchronized execution through a global simulation clock and provides real-time visualization via a localhost WebSocket dashboard.

Architecture
Scenario Engine (Master Clock)
        ↓
Node Processes (Environment + Sensors)
        ↓
Gateway Twin (LoRa PHY/MAC)
        ↓
Control & ML Twin
        ↓
WebSocket Dashboard

Each layer operates independently but remains synchronized through deterministic TICK messages.

Core Features

Distributed node processes

ZeroMQ-based IPC backbone

LoRa PHY/MAC simulation with RF-level modeling

Dual-domain machine learning classification

Configurable scenario engine with speed scaling

Deterministic replay support

Simulation Model

Global simulation time:

t_sim = t_sim + α · Δt

Environmental modeling includes leak ramps, Gaussian pulses, fire precursors, and toxic buildup scenarios.

Network modeling includes:

Time-on-Air: T_sym = 2^SF / BW

Path loss and RSSI calculation

Collision logic with capture effect

Noise floor and SNR modeling

Duty cycle enforcement

Performance Targets

≥100 simulated node processes

100 ms simulation tick

<200 ms dashboard latency

CPU usage below 30% on modern hardware

Purpose

AirShield 2.0 is designed as a scalable research and validation platform for industrial hazard intelligence and wireless network resilience testing.
