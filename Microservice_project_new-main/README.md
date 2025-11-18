# Beautinest - Salon Booking Microservices Project

## Overview
Beautinest is a full-stack salon booking application built with a microservices architecture. The backend is composed of multiple Spring Boot microservices, and the frontend is built with React and Tailwind CSS. The entire system is orchestrated using Docker Compose for easy local development and deployment.

## Features
- User authentication and management
- Salon and service management
- Booking and scheduling
- Payment processing
- Notifications
- Reviews and ratings
- Admin dashboard
- Microservices architecture with service discovery (Eureka)
- API Gateway

## Project Structure
```
├── backend (microservices)
│   ├── user-service
│   ├── salon
│   ├── booking
│   ├── category
│   ├── notifications
│   ├── payment
│   ├── review
│   ├── service-offering
│   ├── gateway-server
│   ├── eurekaserver
│   └── docker-compose
└── frontend
```

## Architecture
- **Spring Boot Microservices**: Each core domain is a separate service.
- **Eureka Server**: Service discovery for all microservices.
- **API Gateway**: Central entry point for all client requests.
- **MySQL**: Each service has its own database.
- **RabbitMQ**: Messaging between services.
- **Keycloak**: Authentication and authorization.
- **Docker Compose**: Orchestrates all services and dependencies.

## Prerequisites
- [Docker & Docker Compose](https://docs.docker.com/get-docker/)
- [Node.js & npm](https://nodejs.org/)

## Getting Started

### 1. Clone the Repository
```sh
git clone <your-repo-url>
cd <project-root>
```

### 2. Run Backend Microservices with Docker Compose
```sh
cd "backend (microservices)/docker-compose/default"
docker-compose up -d
```
- This will build and start all backend services, databases, and dependencies.
- Check running containers:
  ```sh
  docker-compose ps
  ```

### 3. Run the Frontend
```sh
cd frontend
npm install
npm start
```
- The app will be available at [http://localhost:3000](http://localhost:3000) (or another port if 3000 is busy).

### 4. Stopping the Project
```sh
# In the docker-compose directory:
docker-compose down
```

## Environment Variables
- Backend service credentials and secrets are set in `docker-compose.yml`.
- For production, use strong passwords and consider using Docker secrets or `.env` files.

## Contributing
1. Fork the repository
2. Create your feature branch (`git checkout -b feature/YourFeature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/YourFeature`)
5. Create a new Pull Request

## License
This project is licensed under the MIT License.

## Contact
For questions or support, please open an issue or contact the maintainer. 