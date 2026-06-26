BUSINESS_RULES.md v1.0
ServiceFlow ERP - Business Rules Specification
Version History
Version	Date	Changes
1.0.0	2026-06-25	Initial Enterprise ERP v1.0 business rules
1. Field Service Rules
1.1 Job Lifecycle
Created → Job is created, status = PENDING
Assigned → Engineer assigned, status = ASSIGNED
Scheduled → Date/time set, status = SCHEDULED
In Progress → Engineer starts work, status = IN_PROGRESS
On Hold → Work paused, status = ON_HOLD
Completed → Work finished, awaiting customer sign-off
Closed → Customer signed, job archived
1.2 Job Assignment Rules
Only active engineers can be assigned
Engineer must have available capacity
Job priority affects assignment priority
Auto-assignment based on engineer skills and location (future)
1.3 Job Completion Rules
Resolution text is required
Customer signature required if signoff_required = true
Parts used must be recorded if any
GPS location captured at completion
1.4 Pricing Rules
Labor charges calculated from labor_hours × hourly_rate
Parts total = sum of (quantity × unit_price) for all parts
Travel charges based on distance or flat rate
Total = Labor + Parts + Travel
2. Workshop Rules
2.1 Ticket Lifecycle
Received → Ticket created, awaiting assessment
In Diagnosis → Being diagnosed
Awaiting Parts → Parts ordered, pending arrival
In Repair → Being repaired
Quality Check → Testing completed
Ready for Delivery/Pickup → Waiting for customer
Delivered/Collected → Customer received
Closed → Ticket archived
2.2 Workshop Pricing
Labor charges = labor_hours × workshop_hourly_rate
Parts from inventory deducted automatically
Diagnosis fee if no repair done
Storage charges after free period (7 days)
3. AMC Rules
3.1 Contract Rules
Contract start_date must be before end_date
Contract value based on number of assets and service level
Auto-renew if auto_renew = true and renewed 30 days before expiry
Contract coverage checked against asset warranty
3.2 Visit Scheduling
Schedule type frequency:
WEEKLY: Every week
MONTHLY: Every month
QUARTERLY: Every 3 months
HALF_YEARLY: Every 6 months
YEARLY: Every year
Visit must be completed within SLA hours
Missed visits trigger escalation
3.3 SLA Rules
Response time: Time to acknowledge/visit
Resolution time: Time to complete repair
SLA breach triggers notification to manager
4. Inventory Rules
4.1 Stock Movement Types
Type	Description	Stock Effect
STOCK_IN	Purchase receipt	+Quantity
STOCK_OUT	Sale/usage	-Quantity
TRANSFER_IN	From another warehouse	+Quantity
TRANSFER_OUT	To another warehouse	-Quantity
ADJUSTMENT	Stock count correction	+/-Quantity
RETURN_IN	Customer return	+Quantity
RETURN_OUT	Return to vendor	-Quantity
4.2 Stock Validation
Cannot sell more than available quantity
Negative stock not allowed (configurable)
Serial number required for tracked products
Expiry date validation for expiring items
4.3 Reorder Rules
Auto-generate purchase requisition when stock ≤ reorder_point
Suggest optimal order quantity based on history (future)
5. Procurement Rules
5.1 Purchase Order Workflow
Draft → Created, not submitted
Pending Approval → Submitted, awaiting approval
Approved → Approved, ready to send
Ordered → Sent to vendor
Partial Received → Some items received
Received → All items received
Cancelled → PO cancelled
5.2 Approval Rules
PO value thresholds determine approver:
< $1,000: Department Head
$1,000 - $10,000: Branch Manager
$10,000 - $50,000: Company Admin
$50,000: Multiple approvers

Configurable per company
5.3 Goods Receipt Rules
Cannot receive more than ordered quantity (with tolerance)
Quality check before accepting
Rejected items go back to vendor
6. Sales & Billing Rules
6.1 Quotation Rules
Quote valid for validity period (default: 30 days)
Quote can be sent to multiple contacts
Quote expires if not accepted within validity
Expired quotes can be reactivated
6.2 Invoice Rules
Invoice number format: INV-{YEAR}-{SEQUENCE}
Invoice can be created from quotation
Partial invoicing allowed (configurable)
Invoice can be cancelled only if unpaid
6.3 Payment Rules
Payment recorded against specific invoice
Overpayment creates credit note
Underpayment updates invoice balance
Payment methods: Cash, Bank Transfer, Cheque, Card, UPI, NEFT, RTGS
6.4 Tax Calculation
Tax type: Inclusive or Exclusive
CGST/SGST for intra-state
IGST for inter-state
Tax rates configurable per product/category
7. HR Rules
7.1 Attendance Rules
Check-in required to start workday
Check-out required to end workday
Auto-checkout after shift end time + grace period
Late arrival if check-in > shift start + grace
Overtime calculated if work > scheduled hours
7.2 Leave Rules
Leave balance checked before approval
Negative balance requires special approval
Leave cannot overlap with existing approved leave
Partial day leave supported
Leave carry-forward based on type rules
7.3 Working Days
Standard: Monday to Friday
Configurable per branch
Holidays excluded from attendance
8. Customer Rules
8.1 Customer Types
INDIVIDUAL: Single person customer
COMPANY: Business/corporate customer
8.2 Credit Rules
Credit limit enforced on invoicing
Over-credit requires approval
Credit hold prevents new invoices
8.3 Customer Deletion
Cannot delete customer with:
Active field jobs
Open invoices
Active AMC contracts
Soft delete only
9. Numbering Rules
9.1 Number Formats
Entity	Format	Example
Customer	CUST-{YYYY}-{SEQ}	CUST-2026-00001
Field Job	FJ-{YYYY}-{SEQ}	FJ-2026-00001
Workshop Ticket	WT-{YYYY}-{SEQ}	WT-2026-00001
Invoice	INV-{YYYY}-{SEQ}	INV-2026-00001
Quotation	QUOT-{YYYY}-{SEQ}	QUOT-2026-00001
Purchase Order	PO-{YYYY}-{SEQ}	PO-2026-00001
Payment	PAY-{YYYY}-{SEQ}	PAY-2026-00001
Employee	EMP-{SEQ}	EMP-00001
9.2 Sequence Reset
Yearly reset for customer, field jobs, invoices, etc.
Sequential for employees
10. Validation Rules
10.1 Email Validation
RFC 5322 compliant
MX record check optional
10.2 Phone Validation
Country code required for international
10-digit minimum for mobile
10.3 Address Validation
Google Maps API integration for validation (future)
Required fields: address_line_1, city, postal_code, country
10.4 Date Validation
Past dates allowed for historical entries
Future dates limited to 1 year for most entities
No end date before start date
11. Workflow Rules
11.1 Approval Workflows
Multi-level approval based on amount/impact
Sequential approval chain
Parallel approval for multiple approvers
Delegation of approval authority
11.2 Notification Triggers
Job assigned → Engineer notified
Job completed → Customer notified
Invoice generated → Customer notified
Payment received → Customer notified
Leave requested → Manager notified
Stock low → Inventory Manager notified
AMC expiring → Customer + Manager notified
12. Data Retention Rules
Data Type	Retention Period	Reason
Audit Logs	7 years	Compliance
Invoices	7 years	Tax compliance
Employee Records	7 years after termination	Legal
Customer Data	Until deleted + 30 days	GDPR
Financial Transactions	10 years	Legal
System Logs	90 days	Operations
