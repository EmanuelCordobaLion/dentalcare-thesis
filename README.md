# DentalCare – Academic Thesis Project

DentalCare is a full-stack web application designed for the management of dental clinics.  
It provides a modern platform for handling appointments, patient records, clinical history, treatments, prescriptions, and real-time communication between dentists and patients.

This project was developed as a **university thesis** for the Technical Degree in Programming at **Universidad Tecnológica Nacional (UTN), Argentina**, and is maintained as a **personal portfolio project**.

---

## Table of Contents

- Overview
- Main Features
- Architecture Overview
- Technologies and Tools
- Prerequisites
- How to Run Locally
- Academic Context
- Notes and Limitations
- Future Improvements
- License

---

## Overview

DentalCare enables dental professionals to manage their practice operations digitally, while allowing patients to access their medical records, schedule appointments, view treatment history, and communicate with dentists through an intuitive web interface.

This project demonstrates the implementation of a **microservices architecture**, **RESTful APIs**, **real-time communication**, and **secure authentication mechanisms** in a complex full-stack application.

---

## Main Features

- **User Management**: Role-based access control for administrators, dentists, and patients
- **Patient Management**: Centralized patient database with personal and medical information
- **Appointment Scheduling**: Calendar-based system with status tracking (scheduled, confirmed, completed, cancelled)
- **Clinical History**: Digital medical records with file attachments and search functionality
- **Treatment Management**: Tracking of treatments, sessions, and progress
- **Prescription Management**: Prescription creation with PDF generation
- **Odontogram**: Visual dental chart for oral health tracking
- **Real-time Chat**: WebSocket-based messaging between dentists and patients
- **Email Notifications**: Automated notifications for appointments and password recovery
- **Admin Dashboard**: Administrative interface for system management
- **Google OAuth Integration**: Social authentication option

---

## Architecture Overview

The system follows a **microservices architecture** with clear separation of concerns.

### Backend Services

**API Gateway** (`gateway/`)
- Spring Cloud Gateway
- Central entry point for all client requests
- JWT validation and request routing
- CORS handling

**Users Service** (`users/`)
- Authentication and authorization
- JWT token generation and validation
- User profile management
- Google OAuth integration
- Password recovery
- Email service integration

**Core Service** (`be-core/`)
- Business logic
- Patient and appointment management
- Treatments and prescriptions
- Clinical history
- Odontogram functionality
- Cloudinary file storage
- WebSocket chat server

---

### Frontend

**Angular Portal** (`dental-portal/`)
- Angular 19 with TypeScript
- Angular Material + Tailwind CSS
- Role-based route guards
- Reactive forms and HTTP interceptors
- Server-side rendering (SSR)
- Responsive UI

---

### Data Layer

- **MySQL 8.0** (separate databases per service)
    - `dental_users`
    - `dental_core`
- **JPA / Hibernate**
- **Database seeding** for development and testing

---

### Communication

- **REST APIs** for synchronous communication
- **WebSocket (STOMP)** for real-time messaging
- **Email service** for notifications

---

## Technologies and Tools

### Backend
- **Java**: 17
- **Spring Boot**: 3.5.6
- **Spring Cloud Gateway**: 2025.0.0
- **Security**: Spring Security, JWT (JJWT 0.12.x)
- **Database**: MySQL 8.0, JPA/Hibernate
- **Build Tool**: Maven
- **Testing**: JUnit 5, Spring Boot Test
- **Documentation**: SpringDoc OpenAPI (Swagger)
- **Utilities**: Lombok, ModelMapper

### Frontend
- **Angular**: 19.2.0
- **TypeScript**: 5.7.2
- **UI**: Angular Material 19.2.19, Tailwind CSS 4.1.14
- **State Management**: RxJS
- **Real-time**: STOMP, SockJS
- **Calendar**: FullCalendar
- **Icons**: Lucide Angular

### DevOps
- **Docker** and **Docker Compose**
- **Nginx** (production frontend)
- **CI/CD**: Not configured

### Other Tools
- **Cloudinary**: File storage
- **Google OAuth 2.0**
- **Spring Mail (SMTP)**
- **iText 7**: PDF generation

---

## Prerequisites

- **JDK**: 17+
- **Maven**: 3.6+
- **Node.js**: 18.18.0+
- **Docker & Docker Compose**
- **MySQL 8.0** (if not using Docker)

---

## How to Run Locally

### Option 1: Docker Compose (Recommended)

```bash
git clone <repository-url>
cd DentalCare

docker-compose up --build
