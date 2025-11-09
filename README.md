# Notification Service

Microservice for sending notifications (SMS/Email) in the Hospital Management System.

## Overview

The Notification Service handles sending notifications for various events like appointment confirmations, reschedules, cancellations, etc.

## Features

- ✅ SMS/Email notifications (simulated)
- ✅ Event-based notifications
- ✅ Notification history
- ✅ API version `/v1`
- ✅ OpenAPI 3.0 documentation

## Quick Start

### Prerequisites

- Python 3.8+
- pip

### Installation

```bash
pip install -r requirements.txt
```

### Running Locally

```bash
python app.py
```

The service will start on `http://localhost:8007`

### Using Docker

```bash
docker build -t notification-service:latest .
docker run -p 8007:8007 notification-service:latest
```

### Using Docker Compose

```bash
docker-compose up
```

## API Documentation

Once the service is running, visit:
- Swagger UI: http://localhost:8007/docs
- ReDoc: http://localhost:8007/redoc

## Endpoints

- `POST /v1/notifications` - Send a notification
- `GET /v1/notifications` - List all notifications
- `GET /health` - Health check endpoint

## Environment Variables

- `PORT` - Service port (default: 8007)
- `DATABASE_URL` - Database connection string (default: sqlite:///./notification.db)

## Kubernetes Deployment

```bash
kubectl apply -f k8s/deployment.yaml
```

## Database Schema

**Notifications Table:**
- `notification_id` (Integer, Primary Key)
- `event_type` (String: APPOINTMENT_CONFIRMED, APPOINTMENT_RESCHEDULED, etc.)
- `channel` (String: SMS, EMAIL)
- `recipient` (String)
- `message` (String)
- `metadata` (JSON)
- `sent_at` (DateTime)

## Notification Events

Common event types:
- `APPOINTMENT_CONFIRMED`
- `APPOINTMENT_RESCHEDULED`
- `APPOINTMENT_CANCELLED`
- `APPOINTMENT_COMPLETED`
- `NO_SHOW`

## Contributing

This is part of a microservices architecture. For integration with other services, see the main Hospital Management System documentation.

## License

Academic use only.

