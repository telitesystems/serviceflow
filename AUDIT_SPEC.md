AUDIT_SPEC.md v1.0
ServiceFlow ERP - Audit & Compliance Specification
Version History
Version	Date	Changes
1.0.0	2026-06-25	Initial Enterprise ERP v1.0 audit specification
1. Audit System Overview
1.1 Purpose
The audit system provides comprehensive tracking of all actions within the system, ensuring accountability, compliance, and forensic capability.

1.2 Audit Goals
Accountability: Track who did what, when
Compliance: Meet regulatory requirements (GDPR, SOC 2, etc.)
Security: Detect and investigate suspicious activities
Troubleshooting: Support issue investigation and debugging
Evidence: Provide admissible records for disputes
2. Audit Event Types
2.1 Authentication Events
Event	Description	Data Captured
LOGIN_SUCCESS	Successful login	User, IP, device, timestamp
LOGIN_FAILED	Failed login attempt	User, IP, reason, attempts
LOGOUT	User logout	User, session, duration
PASSWORD_CHANGE	Password updated	User, changed_by, timestamp
PASSWORD_RESET	Password reset requested	User, IP, email sent
SESSION_EXPIRED	Session timeout	User, session, last_activity
MFA_ENABLED	2FA enabled	User, method, timestamp
MFA_DISABLED	2FA disabled	User, timestamp
2.2 Data Events
Event	Description	Data Captured
CREATE	Record created	Entity, ID, data
UPDATE	Record modified	Entity, ID, old_value, new_value
DELETE	Record deleted	Entity, ID, deleted_by
VIEW	Record accessed	Entity, ID, accessed_by
EXPORT	Data exported	Entity, format, records_count
2.3 Business Events
Event	Description
JOB_CREATED	Field job created
JOB_ASSIGNED	Engineer assigned
JOB_STARTED	Work started
JOB_COMPLETED	Job completed
JOB_CLOSED	Job closed with signature
INVOICE_CREATED	Invoice generated
INVOICE_SENT	Invoice sent to customer
PAYMENT_RECEIVED	Payment recorded
PAYMENT_REFUNDED	Refund processed
CONTRACT_SIGNED	AMC contract activated
STOCK_ADJUSTED	Manual stock adjustment
2.4 Admin Events
Event	Description
USER_ROLE_CHANGED	Role assignment modified
PERMISSION_CHANGED	Permission updated
SETTINGS_CHANGED	System settings modified
API_KEY_CREATED	New API key generated
API_KEY_REVOKED	API key invalidated
DATA_IMPORTED	Bulk data import
INTEGRATION_CONFIGURED	Third-party integration set up
3. Audit Log Schema
3.1 Core Fields
{
  "id": "uuid",
  "timestamp": "2026-06-25T10:00:00.000Z",
  
  "actor": {
    "id": "uuid",
    "type": "USER",
    "email": "user@example.com",
    "ip_address": "192.168.1.100",
    "user_agent": "Mozilla/5.0...",
    "session_id": "uuid"
  },
  
  "action": {
    "type": "UPDATE",
    "entity_type": "field_job",
    "entity_id": "uuid"
  },
  
  "changes": {
    "status": {
      "old": "ASSIGNED",
      "new": "IN_PROGRESS"
    },
    "assigned_to": {
      "old": null,
      "new": "uuid"
    }
  },
  
  "context": {
    "request_id": "uuid",
    "source": "API",
    "branch_id": "uuid",
    "company_id": "uuid"
  },
  
  "metadata": {}
}
3.2 Actor Types
Type	Description
USER	Human user
SYSTEM	Automated system action
API_KEY	API client
SCHEDULED_JOB	Background job
4. Audit Implementation
4.1 Python Implementation
from dataclasses import dataclass, field
from datetime import datetime
from uuid import UUID
from typing import Any
from enum import Enum

class AuditAction(str, Enum):
    CREATE = "CREATE"
    UPDATE = "UPDATE"
    DELETE = "DELETE"
    VIEW = "VIEW"
    LOGIN = "LOGIN"
    LOGOUT = "LOGOUT"
    EXPORT = "EXPORT"

@dataclass
class AuditEntry:
    id: UUID
    timestamp: datetime
    actor_id: UUID
    actor_type: str
    actor_email: str
    ip_address: str
    user_agent: str
    action: AuditAction
    entity_type: str
    entity_id: UUID
    changes: dict[str, Any]
    context: dict[str, Any]
    metadata: dict[str, Any] = field(default_factory=dict)
4.2 Audit Service
class AuditService:
    def __init__(
        self,
        audit_repository: AuditRepository,
        current_user_provider: CurrentUserProvider
    ):
        self._repository = audit_repository
        self._user_provider = current_user_provider
    
    async def log(
        self,
        action: AuditAction,
        entity_type: str,
        entity_id: UUID,
        changes: dict[str, Any] = None,
        metadata: dict[str, Any] = None
    ) -> AuditEntry:
        actor = await self._user_provider.get_current()
        
        entry = AuditEntry(
            id=uuid4(),
            timestamp=datetime.utcnow(),
            actor_id=actor.id,
            actor_type="USER",
            actor_email=actor.email,
            ip_address=actor.request_ip,
            user_agent=actor.user_agent,
            action=action,
            entity_type=entity_type,
            entity_id=entity_id,
            changes=changes or {},
            context={
                "request_id": get_request_id(),
                "company_id": actor.company_id,
                "branch_id": actor.branch_id
            },
            metadata=metadata or {}
        )
        
        await self._repository.save(entry)
        return entry
4.3 Decorator for Automatic Auditing
def auditable(entity_type: str):
    """Decorator for auditable service methods."""
    def decorator(func):
        @wraps(func)
        async def wrapper(self, *args, **kwargs):
            # Get before state
            before_state = await self._get_state(*args, **kwargs)
            
            # Execute the operation
            result = await func(self, *args, **kwargs)
            
            # Calculate changes
            after_state = await self._get_state(*args, **kwargs)
            changes = calculate_changes(before_state, after_state)
            
            # Log audit entry
            await self._audit_service.log(
                action=AuditAction.UPDATE,
                entity_type=entity_type,
                entity_id=result.id,
                changes=changes
            )
            
            return result
        return wrapper
    return decorator
5. Retention & Storage
5.1 Retention Policy
Category	Retention	Storage
Authentication Events	7 years	Hot storage, then archive
Data Events	7 years	Hot storage, then archive
Business Events	5 years	Hot storage
Admin Events	7 years	Hot storage, then archive
Session Logs	1 year	Hot storage
5.2 Archival Strategy
Move to cold storage after 1 year
Encrypt archived data
Maintain searchable index
Compress old partitions
6. Query & Reporting
6.1 Query Capabilities
Filter by date range
Filter by user
Filter by entity type
Filter by action type
Filter by IP address
Full-text search in changes
Export to CSV/JSON
6.2 API Endpoints
GET /api/v1/audit-logs
    ?from_date=2026-01-01
    &to_date=2026-06-25
    &user_id=uuid
    &entity_type=field_job
    &action=UPDATE
    &page=1
    &per_page=50

GET /api/v1/audit-logs/{id}

GET /api/v1/audit-logs/export
    ?format=csv
    &from_date=2026-01-01
    &to_date=2026-06-25

GET /api/v1/audit-logs/entity/{entity_type}/{entity_id}
    - Get all audit entries for specific entity
6.3 Compliance Reports
User activity report
Data access report
Security incident report
Data modification report
Export activity report
7. Real-time Monitoring
7.1 Alert Rules
Rule	Condition	Severity
Failed Login Storm	5+ failed logins in 10 min	HIGH
Bulk Delete	10+ deletes in 1 min	HIGH
Sensitive Data Access	Unauthorized data view	MEDIUM
Admin Action	Any admin action	LOW
Data Export	Bulk export	MEDIUM
7.2 SIEM Integration
class SIEMPublisher:
    def __init__(self, siem_client: SIEMClient):
        self._siem = siem_client
    
    async def publish(self, entry: AuditEntry):
        # Transform to SIEM format
        siem_event = {
            "timestamp": entry.timestamp.isoformat(),
            "event_type": f"serviceflow:{entry.action.value}",
            "actor": {
                "id": str(entry.actor_id),
                "email": entry.actor_email,
                "ip": entry.ip_address
            },
            "target": {
                "type": entry.entity_type,
                "id": str(entry.entity_id)
            },
            "changes": entry.changes
        }
        
        await self._siem.send(siem_event)
8. GDPR Compliance
8.1 Data Subject Access Requests (DSAR)
class GDPRService:
    def __init__(
        self,
        audit_repository: AuditRepository,
        user_repository: UserRepository
    ):
        self._audit = audit_repository
        self._users = user_repository
    
    async def generate_user_report(self, user_id: UUID) -> dict:
        """Generate complete audit trail for a user (DSAR)."""
        entries = await self._audit.get_by_user(user_id)
        
        return {
            "data_subject_id": str(user_id),
            "report_date": datetime.utcnow(),
            "total_events": len(entries),
            "events": [self._format_entry(e) for e in entries]
        }
8.2 Right to Erasure
async def anonymize_user_data(user_id: UUID):
    """Anonymize user data for GDPR right to erasure."""
    # Anonymize audit entries
    await audit_repository.anonymize_user(user_id)
    
    # Anonymize personal data in entities
    await anonymize_employees(user_id)
    await anonymize_customers(user_id)
    
    # Note: Authentication logs must be retained for legal compliance
9. Security Considerations
9.1 Audit Log Protection
Immutable storage (WORM)
Cryptographic signing
Tamper detection
Separate access controls
Encrypted at rest and in transit
9.2 Access Controls
Role	Access Level
Super Admin	Full access
Company Admin	Company-level audit logs
Auditor	Read-only
Regular User	Own activity only
9.3 Integrity Verification
class AuditIntegrityService:
    def __init__(self, audit_repository: AuditRepository):
        self._repository = audit_repository
    
    async def verify_integrity(self, start_date: date, end_date: date) -> bool:
        entries = await self._repository.get_range(start_date, end_date)
        
        for entry in entries:
            expected_hash = self._calculate_hash(entry)
            if entry.signature != expected_hash:
                raise IntegrityViolation(f"Audit entry {entry.id} has been tampered")
        
        return True
10. Performance
10.1 Indexing Strategy
-- Composite indexes for common queries
CREATE INDEX idx_audit_user_timestamp ON audit_logs (actor_id, timestamp DESC);
CREATE INDEX idx_audit_entity ON audit_logs (entity_type, entity_id);
CREATE INDEX idx_audit_action ON audit_logs (action, timestamp DESC);
CREATE INDEX idx_audit_company ON audit_logs (company_id, timestamp DESC);

-- Partial indexes for recent data
CREATE INDEX idx_audit_recent ON audit_logs (timestamp DESC)
    WHERE timestamp > NOW() - INTERVAL '90 days';
10.2 Partitioning
-- Monthly partitions
CREATE TABLE audit_logs_2026_06 (
    CHECK (timestamp >= '2026-06-01' AND timestamp < '2026-07-01')
) INHERITS (audit_logs);

-- Automated partition management
CREATE OR REPLACE FUNCTION manage_audit_partitions()
RETURNS void AS $$
BEGIN
    -- Create future partitions
    PERFORM create_partition_if_not_exists('audit_logs', DATE_TRUNC('month', CURRENT_DATE + INTERVAL '2 months'));
    
    -- Archive old partitions
    PERFORM archive_partition_if_old('audit_logs', 12); -- Archive after 12 months
END;
$$ LANGUAGE plpgsql;
11. Compliance Mappings
11.1 SOC 2 Controls
Control	Description	Implementation
CC6.1	Logical access controls	JWT + RBAC audit
CC6.7	Risk mitigation controls	Change audit trail
CC7.2	System monitoring	Real-time alerts
CC8.1	Change management	Audit of all changes
11.2 GDPR Articles
Article	Requirement	Implementation
Art. 5	Data minimization	Selective field tracking
Art. 30	Records of processing	Full audit trail
Art. 33	Breach notification	Alert on suspicious activity
Art. 35	DPIA	Audit of data access
11.3 ISO 27001
Control	Description	Implementation
A.12.4.1	Event logging	All events captured
A.12.4.2	Protection of information	Encrypted storage
A.12.4.3	Administrator logs	Admin actions tracked
A.12.4.4	Clock synchronization	UTC timestamps
