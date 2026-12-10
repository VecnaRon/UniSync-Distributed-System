# UniSync – Distributed Student Information System

**A Browser-Based Distributed Systems Simulation**

UniSync is a web-based simulation of a Distributed Student Information System designed for a university operating across multiple geographical campuses.

The project demonstrates how multiple campus nodes can communicate, share academic resources, synchronize records, manage conflicting updates, and maintain service availability when an individual campus becomes unavailable.

The simulation represents three university campuses: Nairobi, Mombasa, and Kisumu.

---

## Project Overview

Universities operating across different campuses may face challenges when managing student information independently. These challenges include duplicated records, inconsistent information, communication difficulties, and service interruptions.

UniSync demonstrates a proposed distributed solution where different campus nodes cooperate to provide access to shared university information through a common interface.

The main objective is to demonstrate fundamental distributed systems concepts through an interactive browser-based simulation.

## Main Features

### 1. Dashboard
Provides an overview of the system, including campus information, available resources, and general system status.

### 2. Student Management
Allows users to view, add, and manage student records within the simulation.

### 3. Course Management
Demonstrates how course information can be managed and shared across different campus nodes.

### 4. Lecturer Management
Provides a section for viewing and managing lecturer information.

### 5. Examination Results
Demonstrates the management of student examination records within the distributed environment.

### 6. Network and Campus Nodes
Represents the three participating campuses:
- Campus A – Nairobi
- Campus B – Mombasa
- Campus C – Kisumu

Users can simulate campus node availability and failure.

### 7. Data Synchronization and Consistency
Demonstrates synchronization between campus nodes and how conflicting updates can be detected.

The simulation uses version-based concurrency control. When two updates conflict, an outdated update is rejected to prevent it from silently overwriting a newer accepted change.

### 8. Fault Tolerance
Allows users to simulate a campus node becoming unavailable and subsequently restoring it.

The simulation demonstrates how the remaining available nodes can continue operating and how synchronization can take place after recovery.

### 9. Security and Audit
Demonstrates security-related concepts such as authentication, authorization, access control, and activity monitoring.

### 10. Performance Evaluation
Displays simulated performance indicators, including:
- Response time
- Availability
- Throughput
- Recovery time

These indicators demonstrate how the performance and reliability of a distributed system can be evaluated.

---

## System Architecture

UniSync represents a hybrid, multi-tier distributed architecture.

The proposed architecture includes:

- **Campus Nodes:** Represent individual university campuses.
- **Central Coordination Service:** Represents the coordination of communication, synchronization, and conflict management.
- **Shared Resources:** Student records, courses, lecturer information, and examination results.
- **Communication:** Represents interaction between distributed components through network communication mechanisms.

The simulation illustrates communication and coordination concepts associated with distributed services, REST/RPC, and message passing.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | System structure |
| CSS3 | Interface design and styling |
| Vanilla JavaScript | System functionality and simulation |
| Browser | Running the application |

The project does not require a frontend framework or additional package installation.

---

## How to Run the Project

1. Clone or download this repository.
2. Open the project folder.
3. Locate `index.html`.
4. Double-click the file to open it in a web browser.
5. Navigate through the different system modules and test the available simulation features.

Alternatively, open the folder in Visual Studio Code and use the Live Server extension.

---

## Demonstration Guide

For a quick demonstration, follow these steps:

1. Open the Overview Dashboard.
2. Navigate to Network & Nodes to view the three campuses.
3. Open Students to demonstrate student record management.
4. Navigate to Synchronization to demonstrate conflicting updates.
5. Return to Network & Nodes to simulate a campus failure and recovery.
6. Open Security & Audit to view the security section.
7. Open Performance to view the system performance indicators.

---

## Important Implementation Note

UniSync is an educational frontend simulation developed to demonstrate distributed systems concepts.

The campus nodes, communication, synchronization, conflict handling, fault tolerance, and performance indicators are simulated locally using JavaScript.

The application does not currently connect to three physical campus servers, a real distributed database, or an external university network. Data is not persistently stored and may reset when the page is refreshed.

Security features are also demonstrative and should not be considered a production-ready security implementation.

---

## Project Information

**Project Name:** UniSync – Distributed Student Information System

**Project Type:** Distributed Systems Group Practical / Design Exercise

**Academic Context:** University Multi-Campus Information Management

**Campus Representation:** Nairobi, Mombasa, and Kisumu

**Development Approach:** Vanilla HTML, CSS, and JavaScript

---

## Project Objective

To demonstrate how a distributed student information system can support resource sharing, communication, synchronization, consistency, fault tolerance, security, and performance evaluation across multiple university campuses.

**UniSync – Connecting Campuses Through Distributed Systems.**
