# MedConnect – Medical Appointment Platform

MedConnect is a microservices-based web application designed to connect patients and doctors. It allows patients to find doctors, manage appointments, and access medical services through a simple web interface.

The project demonstrates communication between microservices using REST, gRPC, and SOAP.

## Features

- **Authentication:** Patient and doctor registration and login.
- **Doctor Directory:** View doctor profiles, specialties, addresses, schedules, and prices.
- **Appointment Management:** Book, cancel, and manage appointments.
- **Consultation:** Complete consultations and generate medical prescriptions.
- **Notifications:** Appointment and consultation notifications.
- **Insurance:** Simulated insurance reimbursement requests.

## Architecture

The application uses 6 microservices connected through an API Gateway.

| Microservice | Responsibility | Communication |
|---|---|---|
| auth-service | Authentication and JWT tokens | REST + gRPC |
| directory-service | Doctor profiles and private notes | REST + gRPC |
| appointment-service | Appointments and schedules | REST + gRPC |
| consultation-service | Consultations and prescriptions | gRPC |
| notification-service | Notifications and alerts | gRPC |
| insurance-service | Insurance reimbursement | SOAP |

### Communication Protocols

- **REST:** Communication between the web interface, API Gateway, and services.
- **gRPC:** Fast communication between internal microservices using Protocol Buffers.
- **SOAP:** Communication with the insurance service using WSDL and XML.

## Technologies Used

**Backend**
- Node.js
- Express.js
- gRPC
- Protocol Buffers
- SOAP / WSDL

**Frontend**
- HTML
- CSS
- JavaScript

**Databases**
- MySQL – Authentication
- PostgreSQL – Appointments
- MongoDB – Doctor directory

**Security**
- JWT (JSON Web Tokens)
- bcrypt password hashing
- Role-based access control

**Deployment**
- Docker
- Docker Compose

## Getting Started

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
cd MedConnect
```

### 2. Start the application

Make sure Docker and Docker Compose are installed.

```bash
docker compose up --build
```

### 3. Open the application

Once the services are running, open:

```text
http://localhost:3000
```

## Main Application Workflow

1. A doctor creates an account and publishes their profile.
2. A patient registers and searches for doctors.
3. The patient books an available appointment.
4. The doctor completes the consultation and generates a prescription.
5. An insurance reimbursement request is sent through SOAP.
6. The notification service informs the patient.

## Security

- Passwords are hashed using bcrypt.
- JWT tokens are used for authentication.
- Access is controlled according to user roles.
- Doctors can only access their own private data.

## Current Limitations

- HTTPS and TLS between services are not implemented.
- Input validation is still basic.
- Notifications are currently displayed in service logs.
- Insurance reimbursement is simulated.

## Future Improvements

- Real email and SMS notifications.
- Video consultations.
- HTTPS and TLS implementation.
- Message queues for asynchronous communication.
- Automated testing.

## Project Team

- Ayoub Khelifi
- Amenallah Ben Lella
- Jacer Ferhi

---

**MedConnect – Connecting Patients and Doctors Through Microservices.**
