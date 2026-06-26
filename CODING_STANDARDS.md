CODING_STANDARDS.md v1.0
ServiceFlow ERP - Coding Standards
Version History
Version	Date	Changes
1.0.0	2026-06-25	Initial Enterprise ERP v1.0 coding standards
1. General Guidelines
1.1 Core Principles
DRY - Don't Repeat Yourself
KISS - Keep It Simple, Stupid
YAGNI - You Aren't Gonna Need It
SOLID - Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion
1.2 Code Quality Goals
No placeholder code - All code must be complete and functional
No code duplication - Extract common logic to shared modules
Clean code - Readable, maintainable, testable
2. Python Standards
2.1 Style Guide
Follow PEP 8 with max line length of 100 characters
Use 4 spaces for indentation (no tabs)
Use blank lines to separate functions and classes
Maximum 3 blank lines between top-level definitions
2.2 Type Hints
# Required for all function signatures
from typing import Optional, List, Dict, Any

def calculate_total(
    items: List[Dict[str, Any]],
    tax_rate: float,
    discount: Optional[float] = None
) -> float:
    """Calculate total with tax and optional discount."""
    pass
2.3 Imports
# Standard library
import os
import sys
from typing import Optional
from datetime import datetime

# Third-party
import pytest
from pydantic import BaseModel, Field

# Local application
from app.domain.entities import User, Role
from app.application.services import UserService
2.4 Classes and Functions
# Good
class UserRepository:
    def __init__(self, session: Session) -> None:
        self._session = session
    
    async def get_by_id(self, user_id: UUID) -> Optional[User]:
        return await self._session.get(User, user_id)

# Bad - no type hints
def get_by_id(user_id):
    return session.get(User, user_id)
2.5 Constants and Enums
from enum import Enum, auto

class UserRole(str, Enum):
    ADMIN = "admin"
    MANAGER = "manager"
    EMPLOYEE = "employee"

class JobStatus(str, Enum):
    PENDING = "pending"
    IN_PROGRESS = "in_progress"
    COMPLETED = "completed"

MAX_RETRY_ATTEMPTS = 3
DEFAULT_PAGE_SIZE = 20
2.6 Async/Await
# Always use async/await for I/O operations
async def get_user(user_id: UUID) -> Optional[User]:
    async with get_session() as session:
        return await session.get(User, user_id)

# Avoid blocking operations
# Bad
def fetch_data():
    response = requests.get(url)  # Blocking!

# Good
async def fetch_data():
    async with httpx.AsyncClient() as client:
        response = await client.get(url)
2.7 Dataclasses and Pydantic
from dataclasses import dataclass
from pydantic import BaseModel, Field, EmailStr

# Pydantic for API DTOs
class UserCreateDTO(BaseModel):
    email: EmailStr
    first_name: str = Field(..., min_length=1, max_length=100)
    last_name: str = Field(..., min_length=1, max_length=100)
    
    model_config = {"str_strip_whitespace": True}

# Dataclass for internal data structures
@dataclass
class PaginationParams:
    page: int = 1
    per_page: int = 20
    max_per_page: int = 100
3. Project Structure
3.1 Backend Structure (DDD)
backend/
├── app/
│   ├── __init__.py
│   ├── main.py                 # Application entry point
│   ├── config.py              # Configuration
│   │
│   ├── common/                 # Shared utilities
│   │   ├── __init__.py
│   │   ├── exceptions.py
│   │   ├── pagination.py
│   │   ├── decorators.py
│   │   └── utils.py
│   │
│   ├── domain/                 # Domain layer
│   │   ├── __init__.py
│   │   ├── entities/           # Domain entities
│   │   │   ├── __init__.py
│   │   │   ├── base.py
│   │   │   ├── user.py
│   │   │   ├── customer.py
│   │   │   └── ...
│   │   ├── events/             # Domain events
│   │   │   ├── __init__.py
│   │   │   └── events.py
│   │   └── value_objects/       # Value objects
│   │       ├── __init__.py
│   │       └── money.py
│   │
│   ├── application/             # Application layer
│   │   ├── __init__.py
│   │   ├── services/            # Application services
│   │   │   ├── __init__.py
│   │   │   ├── user_service.py
│   │   │   └── ...
│   │   ├── dto/                 # Data Transfer Objects
│   │   │   ├── __init__.py
│   │   │   ├── user_dto.py
│   │   │   └── ...
│   │   └── use_cases/           # Use cases
│   │       ├── __init__.py
│   │       └── create_user.py
│   │
│   ├── infrastructure/          # Infrastructure layer
│   │   ├── __init__.py
│   │   ├── repositories/         # Repository implementations
│   │   │   ├── __init__.py
│   │   │   ├── user_repository.py
│   │   │   └── ...
│   │   ├── persistence/          # Database models
│   │   │   ├── __init__.py
│   │   │   └── models.py
│   │   ├── messaging/            # Event handlers
│   │   │   ├── __init__.py
│   │   │   └── handlers.py
│   │   └── external/              # External services
│   │       ├── __init__.py
│   │       ├── storage.py
│   │       └── notifications.py
│   │
│   └── presentation/             # Presentation layer
│       ├── __init__.py
│       ├── api/                   # API endpoints
│       │   ├── __init__.py
│       │   ├── routes.py
│       │   ├── schemas.py
│       │   └── middleware.py
│       └── cli/                   # CLI commands
│           ├── __init__.py
│           └── commands.py
│
├── tests/
│   ├── __init__.py
│   ├── conftest.py              # Pytest fixtures
│   ├── unit/
│   │   ├── __init__.py
│   │   ├── services/
│   │   └── domain/
│   └── integration/
│       ├── __init__.py
│       └── api/
│
├── alembic/                      # Database migrations
│   ├── versions/
│   └── env.py
│
├── scripts/                      # Utility scripts
├── requirements.txt
├── pyproject.toml
└── Dockerfile
3.2 Frontend Structure
frontend/
├── src/
│   ├── main.tsx
│   ├── App.tsx
│   ├── api/                     # API client
│   │   ├── client.ts
│   │   ├── endpoints/
│   │   └── types/
│   │
│   ├── components/              # Reusable components
│   │   ├── ui/                  # Base UI components
│   │   ├── forms/               # Form components
│   │   └── layout/              # Layout components
│   │
│   ├── features/                # Feature modules
│   │   ├── customers/
│   │   ├── employees/
│   │   ├── field-jobs/
│   │   └── ...
│   │
│   ├── hooks/                   # Custom React hooks
│   ├── lib/                     # Utilities
│   ├── store/                   # State management
│   ├── types/                   # TypeScript types
│   └── styles/                  # Global styles
│
├── public/
├── package.json
├── tsconfig.json
├── vite.config.ts
└── Dockerfile
4. Database Standards
4.1 SQLAlchemy Models
from datetime import datetime
from uuid import UUID, uuid4
from sqlalchemy import Column, String, Boolean, DateTime, ForeignKey
from sqlalchemy.dialects.postgresql import UUID as PGUUID
from sqlalchemy.orm import relationship, declarative_base

Base = declarative_base()

class BaseModel(Base):
    __abstract__ = True
    
    id = Column(PGUUID(as_uuid=True), primary_key=True, default=uuid4)
    created_at = Column(DateTime(timezone=True), nullable=False, default=datetime.utcnow)
    updated_at = Column(DateTime(timezone=True), nullable=False, default=datetime.utcnow, onupdate=datetime.utcnow)
    created_by = Column(PGUUID(as_uuid=True), ForeignKey("users.id"), nullable=True)
    deleted_at = Column(DateTime(timezone=True), nullable=True)

class User(BaseModel):
    __tablename__ = "users"
    
    email = Column(String(255), nullable=False, unique=True)
    first_name = Column(String(100), nullable=False)
    last_name = Column(String(100), nullable=False)
    is_active = Column(Boolean, default=True, nullable=False)
    
    # Relationships
    roles = relationship("UserRole", back_populates="user")
4.2 Naming Conventions
Tables: snake_case, plural
Columns: snake_case
Indexes: idx_{table}_{columns}
Foreign keys: {referenced_table_singular}_id
5. API Standards
5.1 Request/Response Format
from pydantic import BaseModel
from typing import Generic, TypeVar, Optional

T = TypeVar('T')

class APIResponse(BaseModel, Generic[T]):
    success: bool
    data: Optional[T] = None
    error: Optional[ErrorDetail] = None
    meta: Optional[PaginationMeta] = None
    timestamp: datetime = Field(default_factory=datetime.utcnow)

class ErrorDetail(BaseModel):
    code: str
    message: str
    details: Optional[list[FieldError]] = None
5.2 HTTP Status Codes
Code	Usage
200	Success (GET, PUT, PATCH)
201	Created (POST)
204	No Content (DELETE)
400	Bad Request (validation error)
401	Unauthorized (not authenticated)
403	Forbidden (not authorized)
404	Not Found
409	Conflict
422	Validation Error
429	Rate Limited
500	Internal Server Error
5.3 API Versioning
URL-based: /api/v1/{resource}
Headers: Accept: application/json; version=1
6. Testing Standards
6.1 Test Organization
# tests/conftest.py
import pytest
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession

@pytest.fixture
async def db_session():
    engine = create_async_engine("sqlite+aiosqlite:///:memory:")
    async with AsyncSession(engine) as session:
        yield session

# tests/unit/services/test_user_service.py
import pytest
from app.application.services import UserService

class TestUserService:
    @pytest.fixture
    def user_service(self, user_repository):
        return UserService(repository=user_repository)
    
    async def test_create_user_success(self, user_service):
        # Given
        dto = UserCreateDTO(email="test@example.com", first_name="John", last_name="Doe")
        
        # When
        result = await user_service.create_user(dto)
        
        # Then
        assert result.email == "test@example.com"
6.2 Test Naming
class TestUserService:
    async def test_create_user_with_valid_data_creates_user(self):
        """Test description follows: Given-When-Then pattern"""
        pass
    
    async def test_create_user_with_duplicate_email_raises_error(self):
        pass
6.3 Coverage Requirements
Module	Minimum Coverage
Application Services	90%
Domain Entities	80%
Repositories	70%
API Endpoints	80%
7. Git Standards
7.1 Branch Naming
feature/feature-name
bugfix/bug-description
hotfix/critical-fix
release/v1.0.0
7.2 Commit Messages
<type>(<scope>): <subject>

[optional body]

[optional footer]

Types:
- feat: New feature
- fix: Bug fix
- docs: Documentation
- style: Formatting
- refactor: Code restructuring
- test: Adding tests
- chore: Maintenance

Examples:
feat(auth): add JWT refresh token support
fix(jobs): prevent duplicate job assignment
docs(api): update field job endpoints
7.3 Pull Request Guidelines
Title: Clear description of change
Description: What, Why, How
Screenshots: For UI changes
Linked issues: Use keywords
Required reviewers: 2 minimum
8. Documentation Standards
8.1 Docstrings
def calculate_total(items: list[Item], tax_rate: float) -> float:
    """Calculate total price including tax.
    
    Args:
        items: List of items to calculate
        tax_rate: Tax rate as decimal (e.g., 0.1 for 10%)
    
    Returns:
        Total price including tax
    
    Raises:
        ValueError: If items list is empty
        ValueError: If tax_rate is negative
    
    Example:
        >>> items = [Item(price=100), Item(price=50)]
        >>> calculate_total(items, 0.1)
        165.0
    """
    pass
8.2 README Files
Each module should have a README.md with:

Purpose
Key classes/functions
Usage examples
Dependencies
9. Security Standards
9.1 Input Validation
Always validate at API boundary
Use Pydantic/Schemas for DTOs
Never trust user input
Sanitize before database queries
9.2 Secrets Management
Never commit secrets to git
Use environment variables
Rotate secrets regularly
9.3 SQL Injection Prevention
Always use parameterized queries
Never concatenate user input to SQL
10. Performance Standards
10.1 Database
Add indexes for frequently queried columns
Use pagination for large datasets
Optimize N+1 queries with eager loading
Use database connection pooling
10.2 Caching
Cache expensive operations
Use appropriate TTL
Implement cache invalidation
10.3 Async Operations
Use async for I/O operations
Avoid blocking calls
Use connection pools
