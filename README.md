# Multi-Backend Microservice Platform

A comprehensive microservices architecture platform built with Node.js, TypeScript, and Express, featuring multiple specialized services for salon management, digital cards, e-commerce, and more.

## 🏗️ Architecture Overview

This platform follows a microservices architecture pattern with an API Gateway handling routing and service orchestration. Services communicate via RabbitMQ for event-driven operations and use Redis for caching and session management.

## 📦 Services

### Core Services

- **API Gateway** (Port: 3010)
  - Central entry point for all client requests
  - Request routing and load balancing
  - Authentication and authorization middleware
  - Rate limiting and request validation

- **Admin Service**
  - Administrative operations and management
  - User role and permission management
  - System configuration

- **User Service**
  - User authentication and authorization
  - Profile management
  - User data operations

### Business Services

- **Saloon Service**
  - Salon management system
  - Appointment scheduling
  - Staff and branch management
  - Financial transactions and reporting
  - HRM and staff management
  - Payment processing

- **Service Partner Service** (TypeScript)
  - Service provider management
  - Partner onboarding and verification
  - Google authentication integration
  - Recharge integration

- **Channel Partner Service**
  - Channel partner operations
  - Commission management
  - Partner analytics

### Product Services

- **Digital Card Service**
  - Digital business card creation and management
  - Card sharing and analytics
  - WhatsApp integration
  - Push notification service

- **E-Card Service**
  - Electronic card management
  - Invoice generation
  - Analytics and reporting
  - Multi-role support (Admin, Channel Partner, Service Partner)

- **Recharge Service**
  - Mobile and DTH recharge operations
  - Payment gateway integration
  - Transaction management

### Specialized Services

- **Notification Service** (TypeScript)
  - Multi-channel notifications (Email, SMS, Push)
  - Template management
  - Notification scheduling and tracking

- **Staff CRM Service** (TypeScript)
  - Customer relationship management
  - Lead tracking and management
  - Meta webhook integration
  - Automated follow-ups

- ** Vehicle Service** (TypeScript)
  - Vehicle management system
  - Clean architecture implementation
  - Domain-driven design

- ** Service** (TypeScript)
  - Service management platform
  - Clean architecture pattern
  - Domain-driven design

## 🛠️ Technology Stack

### Backend
- **Runtime**: Node.js
- **Languages**: JavaScript, TypeScript
- **Framework**: Express.js
- **Database**: MySQL with Sequelize ORM
- **Caching**: Redis
- **Message Queue**: RabbitMQ
- **Authentication**: JWT, Firebase Auth, Google OAuth

### DevOps
- **Containerization**: Docker
- **Orchestration**: Docker Compose
- **Process Management**: PM2 (implied)

### Cloud Services
- **AWS S3**: File storage
- **AWS SES**: Email service
- **Firebase**: Authentication and push notifications

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- Docker and Docker Compose
- MySQL database
- Redis server
- RabbitMQ server

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd multibackend-microservice
   ```

2. **Install dependencies for each service**
   ```bash
   # Install root dependencies
   npm install

   # Install service-specific dependencies
   cd admin-service && npm install && cd ..
   cd api-gateway && npm install && cd ..
   cd user-service && npm install && cd ..
   # Repeat for other services...
   ```

3. **Configure environment variables**
   
   Each service has an `.env.example` file. Copy and configure:
   ```bash
   # Example for a service
   cd digitalcard-service
   cp .env.example .env
   # Edit .env with your configuration
   ```

4. **Start infrastructure services**
   ```bash
   docker-compose up -d redis rabbitmq
   ```

5. **Start all services**
   
   Using Docker Compose:
   ```bash
   docker-compose up -d
   ```
   
   Or using the batch script (Windows):
   ```bash
   start-all-services.bat
   ```

## 🔧 Configuration

### Environment Variables

Each service requires specific environment variables. Common variables include:

```env
# Database
DB_HOST=localhost
DB_PORT=3306
DB_NAME=database_name
DB_USER=username
DB_PASSWORD=password

# Redis
REDIS_URL=redis://localhost:6379

# RabbitMQ
RABBITMQ_URL=amqp://localhost:5672

# JWT
JWT_SECRET=your_jwt_secret
JWT_EXPIRY=24h

# AWS
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
AWS_REGION=us-east-1
S3_BUCKET_NAME=your_bucket_name

# Firebase
FIREBASE_PROJECT_ID=your_project_id
FIREBASE_PRIVATE_KEY=your_private_key
FIREBASE_CLIENT_EMAIL=your_client_email
```

### Service Ports

| Service | Port |
|---------|------|
| API Gateway | 3010 |
| Admin Service | 3001 |
| User Service | 3002 |
| Saloon Service | 3003 |
| Digital Card Service | 3004 |
| E-Card Service | 3005 |
| Recharge Service | 3006 |
| Channel Partner Service | 3007 |
| Service Partner Service | 3008 |
| Notification Service | 3009 |
| Staff CRM Service | 3011 |
|  Vehicle Service | 3012 |
|  Service | 3013 |

## 📚 API Documentation

Detailed API documentation is available for specific services:

- [Saloon Service API](./saloon/API_DOCUMENTATION.md)
- [Saloon Management API](./saloon/SALON_MANAGEMENT_API.md)
- [Admin Dashboard API](./saloon/ADMIN_DASHBOARD_API.md)
- [Financial Transactions API](./saloon/FINANCIAL_TRANSACTIONS_API.md)
- [HRM Staff Management API](./saloon/HRM_STAFF_MANAGEMENT_API.md)
- [Payment API](./saloon/PAYMENT_API_DOCS.md)
- [Transaction Report API](./saloon/TRANSACTION_REPORT_API.md)
- [E-Card Analytics API](./ecard-service/ANALYTICS_API_DOCUMENTATION.md)
- [Service Partner Google Auth](./servicepartner-service/GOOGLE_AUTH.md)
- [Service Partner Recharge Integration](./servicepartner-service/RECHARGE_INTEGRATION.md)
- [Staff CRM Meta Webhook](./staffcrm-service/META_WEBHOOK_SETUP.md)

## 🏛️ Architecture Patterns

### Microservices Architecture
- Independent service deployment
- Service isolation and scalability
- Event-driven communication via RabbitMQ
- API Gateway pattern for unified entry point

### Clean Architecture (TypeScript Services)
- Domain-driven design
- Separation of concerns
- Dependency inversion
- Testable and maintainable code

### Service Communication
- **Synchronous**: REST APIs via API Gateway
- **Asynchronous**: Event-driven via RabbitMQ
- **Caching**: Redis for session and data caching

## 🔐 Security

- JWT-based authentication
- Role-based access control (RBAC)
- Firebase authentication integration
- Google OAuth 2.0
- Request validation and sanitization
- Rate limiting at API Gateway
- Secure environment variable management

## 📊 Monitoring & Utilities

- `monitor-services.js` - Service health monitoring
- `check-env.js` - Environment configuration validation
- Service-specific test scripts for debugging

## 🐳 Docker Support

Each service includes a Dockerfile for containerization. Use Docker Compose for orchestration:

```bash
# Build all services
docker-compose build

# Start all services
docker-compose up -d

# View logs
docker-compose logs -f [service-name]

# Stop all services
docker-compose down
```

## 🧪 Testing

Service-specific test files are available:

```bash
# Example: Test digital card service
cd digitalcard-service
node test-push-service.js

# Test e-card analytics
cd ecard-service
node test-analytics.js
```

## 📁 Project Structure

```
multibackend-microservice/
├── admin-service/           # Admin operations
├── api-gateway/             # API Gateway & routing
├── channelPartner-service/  # Channel partner management
├── digitalcard-service/     # Digital card platform
├── ecard-service/           # E-card management
├── notification-service/    # Notification system (TS)
├── recharge-service/        # Recharge operations
├── saloon/                  # Salon management system
├── -vehicle-service/  # Vehicle management (TS)
├── service-service/   # Service management (TS)
├── servicepartner-service/  # Service partner platform (TS)
├── staffcrm-service/        # Staff CRM system (TS)
├── user-service/            # User management
├── superAdmin/              # Super admin routes
├── docker-compose.yml       # Docker orchestration
├── start-all-services.bat   # Windows startup script
└── README.md               # This file
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 Development Guidelines

- Follow existing code structure and patterns
- Write meaningful commit messages
- Update documentation for new features
- Test thoroughly before submitting PRs
- Use TypeScript for new services
- Follow clean architecture principles

## 🔄 Service Dependencies

```
API Gateway
    ├── Redis (Caching)
    ├── RabbitMQ (Message Queue)
    └── All Microservices

Each Microservice
    ├── MySQL Database
    ├── Redis (Optional)
    ├── RabbitMQ (Event Handling)
    └── Firebase (Authentication)
```

## 📞 Support

For issues and questions:
- Check service-specific documentation
- Review API documentation
- Check environment configuration
- Verify service health using monitoring tools

## 📄 License

[Specify your license here]

## 🎯 Roadmap

- [ ] Kubernetes deployment configuration
- [ ] Comprehensive API documentation with Swagger
- [ ] Automated testing suite
- [ ] CI/CD pipeline setup
- [ ] Service mesh implementation
- [ ] Centralized logging with ELK stack
- [ ] Distributed tracing
- [ ] Performance monitoring and alerting

---

**Note**: This is a production-grade microservices platform. Ensure proper security configurations and environment variables before deployment.
