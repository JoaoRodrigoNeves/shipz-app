# Shipz — Logistics Management Platform

## Overview

Shipz is a full-stack logistics management platform developed as part of a Bachelor's degree in Computer Engineering.

The application provides a centralised platform for product manufacturers, logistics operators and customers to manage orders, shipments and sensor data.

## Features

- User authentication and multiple user roles
- Product and shipment management
- Customer order management
- Sensor data collection and monitoring
- CSV data import
- Interactive dashboards
- REST API integration
- Relational database persistence

## Technology Stack

| Layer | Technologies |
|---|---|
| Backend | Java 11, Jakarta EE 9.1 |
| Frontend | Vue 3, Vuetify, Pinia, Vite |
| Database | PostgreSQL |
| ORM | Hibernate |
| Application Server | WildFly |
| Infrastructure | Docker Compose |
| Build Tools | Maven, npm, Make |

## Architecture

```mermaid
flowchart TD
    A[Users] --> B[Vue.js Frontend]
    B -->|REST API| C[Java / Jakarta EE]
    C --> D[Hibernate]
    D --> E[(PostgreSQL)]
```

## Repository Structure

- `backend/` — Java backend and REST API
- `frontend/` — Vue.js web application
- `CSV/` — Sample CSV data

## Getting Started

### Prerequisites

- Java 11
- Maven
- Node.js and npm
- Docker and Docker Compose
- Make

### Backend

```bash
cd backend
make up
make monitor
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### Sensor Data

Sensor observations can be imported using CSV files with the following format:

```text
sensor_code;value
```

## Academic Context

This project was developed during the Bachelor's degree in Computer Engineering at the Polytechnic Institute of Leiria.

It focuses on enterprise application development, REST API design, database integration, containerised environments and full-stack software engineering.

## Disclaimer

This is an academic project intended for educational and demonstration purposes. It is not intended for production use.
