Survey system

Microservices architecture 

1. User management service(SQL)
2. Questionnaires service (MongoDB)
3. UserAnswers service (MongoDB)

4. Identity service (MongoDB/SQL, opportunity to move it to AWS Cognito, OAuth)

5. Gateway (Ocelot)
6. Content  service (CRM)

7. Scheduler

8. Reporting service

9. UserTasksService

API

1. Public outer API - REST
2. Private synchronous internal API - gRPC
3. Private asynchronous internal API - RabbitMQ/Apache Kafka

Environment
Docker, docker-compose, NET 6.

Need to use:
MediatrR
FluentValidatuin
AutoMapper
Polly
Redis
Serilog/NLog


Test:



