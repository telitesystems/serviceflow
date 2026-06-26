AGENTS.md v1.0
Enterprise ERP Coding Instructions
Project Identity
Project Name: ServiceFlow ERP
Version: 1.0.0
Type: Enterprise Resource Planning System
Domain: Computer Sales, Service, AMC, Inventory, Field Service
Mission
Build a production-ready, multi-tenant Enterprise Resource Planning system for computer sales, service, AMC (Annual Maintenance Contracts), inventory management, and field service operations. The system must support multiple companies, multiple branches, hundreds of employees, and be architected for future SaaS deployment.

Tech Stack
Backend
Runtime: Python 3.13
Framework: Flask 3.x with Flask-RESTX
ORM: SQLAlchemy 2.x with async support
Migrations: Alembic
Database: PostgreSQL 16+
Cache: Redis 7.x
Task Queue: Celery 5.x
Message Broker: Redis (for Celery)
Search: PostgreSQL Full-Text Search / Elasticsearch (future)
Frontend
Framework: React 18+ with TypeScript
Build Tool: Vite 5.x
Styling: TailwindCSS 3.x + shadcn/ui
State Management: Zustand + TanStack Query
Forms: React Hook Form + Zod
Charts: Recharts / Tremor
Infrastructure
Containerization: Docker + Docker Compose
Reverse Proxy: Nginx
WSGI Server: Gunicorn
Object Storage: MinIO / S3-compatible
Monitoring: Prometheus + Grafana
Logging: ELK Stack (future)
Architecture
Domain Driven Design (DDD)
The system follows DDD principles with clear bounded contexts:

Identity & Access - Users, roles, permissions, authentication
Organization - Companies, branches, departments
HR - Employees, attendance, leaves, shifts
CRM - Customers, assets, asset history
Field Service - Field jobs, timelines, GPS locations
Workshop - Workshop tickets, timelines, repairs
Inventory - Products, warehouses, stock, movements
Procurement - Purchase orders, suppliers, vendors
AMC - Contracts, schedules, visits, renewals
Sales - Quotations, invoices, payments
Finance - Expenses, expense categories
Communication - Notifications, messages, activity logs
Audit - Audit logs, system configuration
Layer Structure
├── presentation/          # API endpoints, controllers
├── application/           # Use cases, DTOs, services
├── domain/                # Entities, value objects, events
├── infrastructure/        # Repositories, external services
└── common/                # Utilities, exceptions, helpers
Design Patterns
Repository Pattern
Each aggregate root has a corresponding repository
Repositories handle all database operations
Abstraction allows for easy testing and future changes
# Interface definition
class FieldJobRepository(Protocol):
    def get_by_id(self, id: UUID) -> FieldJob | None: ...
    def save(self, job: FieldJob) -> FieldJob: ...
    def delete(self, id: UUID) -> None: ...

# Implementation
class SQLAlchemyFieldJobRepository:
    def __init__(self, session: Session): ...
Service Layer
Business logic encapsulated in domain services
Application services coordinate use cases
Services are injected via dependency injection
Data Transfer Objects (DTOs)
Request/Response DTOs separate API from domain
Validation handled at DTO level
No domain entities exposed directly to API
Events
Domain events capture important business actions
Event handlers perform side effects asynchronously
Events enable loose coupling between bounded contexts
Dependency Injection
All dependencies injected via constructor
Container manages lifecycle
Easy to swap implementations for testing
Coding Standards
General Principles
No placeholder code - All code must be complete and functional
No code duplication - Extract common logic to shared modules
Single Responsibility - Each class/module has one purpose
Open/Closed - Open for extension, closed for modification
Liskov Substitution - Subtypes must be substitutable
Interface Segregation - Small, focused interfaces
Python Standards
Follow PEP 8 with max line length of 100
Use type hints for all function parameters and return types
Use dataclasses for DTOs and value objects
Use enums for fixed sets of choices
Async/await for I/O operations
Context managers for resource management
Testing Standards
Unit tests for all service classes
Integration tests for all API endpoints
Minimum 80% code coverage for core modules
Use pytest as the testing framework
Use Factory Boy for test fixtures
Mock external dependencies
Documentation Standards
OpenAPI 3.0 documentation for all APIs
Docstrings for all public classes and methods
README files for each module
Inline comments for complex logic only
Milestones
Phase 1: Foundation (Weeks 1-4)
Project scaffolding and Docker setup
Database schema design and migrations
Authentication system (JWT + Refresh tokens)
RBAC implementation
Company/Branch/Department management
Phase 2: Organization & HR (Weeks 5-8)
Employee management
Attendance tracking
Leave management
Shift management
Dashboard with analytics widgets
Phase 3: CRM & Field Service (Weeks 9-12)
Customer management
Asset management
Field job workflow
GPS location tracking
Timeline and updates
Customer signatures
File attachments
Phase 4: Workshop (Weeks 13-16)
Workshop ticket workflow
Repair tracking
Technician assignment
Workshop timeline
Delivery management
Phase 5: Inventory (Weeks 17-20)
Product catalog
Warehouse management
Stock movements
Serial number tracking
Stock alerts and thresholds
Phase 6: Procurement (Weeks 21-24)
Supplier/vendor management
Purchase orders
Purchase approval workflow
Goods receipt
Phase 7: AMC (Weeks 25-28)
AMC contract management
Service schedule creation
Visit tracking
Renewal management
SLA monitoring
Phase 8: Sales & Billing (Weeks 29-32)
Quotation system
Invoice generation
Payment tracking
Expense management
Tax calculations
Phase 9: Communication (Weeks 33-36)
Notification system
Email/SMS integration
Internal messaging
Activity feeds
WebSocket real-time updates
Phase 10: Reporting & Analytics (Weeks 37-40)
Standard reports
Custom report builder
Dashboard customization
Data export (Excel, PDF)
Scheduled reports
Phase 11: Integration & API (Weeks 41-44)
REST API v2
Mobile API endpoints
Third-party integrations
Webhooks
OAuth2 integration
Phase 12: AI & Advanced Features (Weeks 45-48)
Predictive maintenance
Inventory forecasting
Intelligent work order allocation
Chatbot integration
Document OCR
Phase 13: DevOps & Security (Weeks 49-52)
CI/CD pipeline
Container orchestration
Monitoring and alerting
Backup and disaster recovery
Security hardening
Version Control
Branch Strategy
main - Production-ready code
develop - Integration branch
feature/* - Feature development
fix/* - Bug fixes
release/* - Release preparation
Commit Convention
<type>(<scope>): <subject>

<body>

<footer>
Types: feat, fix, docs, style, refactor, test, chore

Environment Configuration
Environment Variables
# Application
APP_ENV=production
APP_DEBUG=false
APP_SECRET_KEY=<secret>

# Database
DATABASE_URL=postgresql+asyncpg://user:pass@host:5432/db
DATABASE_POOL_SIZE=20

# Redis
REDIS_URL=redis://localhost:6379/0
CELERY_BROKER_URL=redis://localhost:6379/1

# Storage
STORAGE_ENDPOINT=http://localhost:9000
STORAGE_ACCESS_KEY=<key>
STORAGE_SECRET_KEY=<secret>
STORAGE_BUCKET=serviceflow

# JWT
JWT_SECRET_KEY=<secret>
JWT_ACCESS_TOKEN_EXPIRES=15m
JWT_REFRESH_TOKEN_EXPIRES=7d

# Email
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=<user>
SMTP_PASSWORD=<password>

# SMS
SMS_PROVIDER=twilio
SMS_API_KEY=<key>
Success Criteria
All milestones completed with tests
Zero critical security vulnerabilities
API documentation complete
Performance benchmarks met
User acceptance testing passed
