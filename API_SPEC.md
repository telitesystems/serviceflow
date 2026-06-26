API_SPEC.md v1.0
ServiceFlow ERP - API Specification
Version History
Version	Date	Changes
1.0.0	2026-06-25	Initial Enterprise ERP v1.0 API specification
1. Overview
1.1 API Architecture
Base URL: /api/v1
Authentication: JWT Bearer tokens
Content-Type: application/json
Response Format: Standard JSON envelope
Pagination: Cursor-based pagination
Rate Limiting: 1000 requests/minute per user
1.2 API Envelope
{
  "success": true,
  "data": { ... },
  "meta": {
    "page": 1,
    "per_page": 20,
    "total": 100,
    "total_pages": 5
  },
  "error": null,
  "timestamp": "2026-06-25T08:00:00Z"
}
1.3 Error Response
{
  "success": false,
  "data": null,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": [
      { "field": "email", "message": "Invalid email format" }
    ]
  },
  "timestamp": "2026-06-25T08:00:00Z"
}
2. Authentication Endpoints
POST /api/v1/auth/login
Login with email and password.

POST /api/v1/auth/refresh
Refresh access token.

POST /api/v1/auth/logout
Logout and invalidate tokens.

POST /api/v1/auth/register
Register new user.

POST /api/v1/auth/forgot-password
Request password reset.

POST /api/v1/auth/reset-password
Reset password with token.

3. User Endpoints
GET /api/v1/users
List all users (paginated).

POST /api/v1/users
Create new user.

GET /api/v1/users/{id}
Get user details.

PUT /api/v1/users/{id}
Update user.

DELETE /api/v1/users/{id}
Soft delete user.

4. Company & Organization Endpoints
GET /api/v1/companies
List companies.

POST /api/v1/companies
Create new company.

GET /api/v1/companies/{id}
Get company details.

PUT /api/v1/companies/{id}
Update company.

GET /api/v1/branches
List branches.

GET /api/v1/departments
List departments.

5. Employee Endpoints
GET /api/v1/employees
List employees.

POST /api/v1/employees
Create employee.

GET /api/v1/employees/{id}
Get employee details.

PUT /api/v1/employees/{id}
Update employee.

DELETE /api/v1/employees/{id}
Soft delete employee.

6. Customer Endpoints
GET /api/v1/customers
List customers.

POST /api/v1/customers
Create customer.

GET /api/v1/customers/{id}
Get customer details.

PUT /api/v1/customers/{id}
Update customer.

DELETE /api/v1/customers/{id}
Soft delete customer.

GET /api/v1/customers/{id}/addresses
Get customer addresses.

GET /api/v1/customers/{id}/assets
Get customer assets.

7. Asset Endpoints
GET /api/v1/assets
List all assets.

POST /api/v1/assets
Register asset.

GET /api/v1/assets/{id}
Get asset details.

PUT /api/v1/assets/{id}
Update asset.

GET /api/v1/assets/{id}/history
Get asset history.

8. Field Job Endpoints
GET /api/v1/field-jobs
List field jobs.

POST /api/v1/field-jobs
Create field job.

GET /api/v1/field-jobs/{id}
Get field job details.

PUT /api/v1/field-jobs/{id}
Update field job.

POST /api/v1/field-jobs/{id}/assign
Assign engineer.

POST /api/v1/field-jobs/{id}/start
Start field job.

POST /api/v1/field-jobs/{id}/complete
Complete field job.

GET /api/v1/field-jobs/{id}/timeline
Get job timeline.

POST /api/v1/field-jobs/{id}/signatures
Add customer signature.

9. Workshop Ticket Endpoints
GET /api/v1/workshop/tickets
List workshop tickets.

POST /api/v1/workshop/tickets
Create ticket.

GET /api/v1/workshop/tickets/{id}
Get ticket details.

POST /api/v1/workshop/tickets/{id}/assign
Assign technician.

POST /api/v1/workshop/tickets/{id}/complete
Complete repair.

GET /api/v1/workshop/tickets/{id}/timeline
Get ticket timeline.

10. Inventory Endpoints
GET /api/v1/products
List products.

POST /api/v1/products
Create product.

GET /api/v1/products/{id}
Get product details.

PUT /api/v1/products/{id}
Update product.

GET /api/v1/products/{id}/stock
Get stock by warehouse.

GET /api/v1/warehouses
List warehouses.

POST /api/v1/warehouses
Create warehouse.

GET /api/v1/stock/movements
List stock movements.

POST /api/v1/stock/transfer
Transfer stock between warehouses.

POST /api/v1/stock/adjustment
Create stock adjustment.

11. Procurement Endpoints
GET /api/v1/vendors
List vendors.

POST /api/v1/vendors
Create vendor.

GET /api/v1/purchase-orders
List purchase orders.

POST /api/v1/purchase-orders
Create purchase order.

POST /api/v1/purchase-orders/{id}/approve
Approve PO.

GET /api/v1/goods-receipt-notes
List GRNs.

12. AMC Endpoints
GET /api/v1/amc/contracts
List AMC contracts.

POST /api/v1/amc/contracts
Create contract.

GET /api/v1/amc/contracts/{id}
Get contract details.

POST /api/v1/amc/contracts/{id}/activate
Activate contract.

GET /api/v1/amc/visits
List AMC visits.

POST /api/v1/amc/visits/{id}/complete
Complete visit.

13. Sales & Billing Endpoints
GET /api/v1/quotations
List quotations.

POST /api/v1/quotations
Create quotation.

GET /api/v1/quotations/{id}
Get quotation details.

POST /api/v1/quotations/{id}/convert-to-invoice
Convert to invoice.

GET /api/v1/invoices
List invoices.

POST /api/v1/invoices
Create invoice.

GET /api/v1/invoices/{id}
Get invoice details.

POST /api/v1/payments
Record payment.

GET /api/v1/payments
List payments.

14. Expense Endpoints
GET /api/v1/expenses
List expenses.

POST /api/v1/expenses
Create expense.

POST /api/v1/expenses/{id}/approve
Approve expense.

GET /api/v1/expense-categories
List categories.

15. Communication Endpoints
GET /api/v1/notifications
List notifications.

PUT /api/v1/notifications/{id}/read
Mark as read.

GET /api/v1/notifications/preferences
Get preferences.

PUT /api/v1/notifications/preferences
Update preferences.

GET /api/v1/messages
List messages.

POST /api/v1/messages
Send message.

16. Report Endpoints
GET /api/v1/reports/sales
Get sales report.

GET /api/v1/reports/inventory
Get inventory report.

GET /api/v1/reports/attendance
Get attendance report.

POST /api/v1/reports/export
Export report.

17. Dashboard Endpoints
GET /api/v1/dashboard
Get dashboard data with widgets.

18. System Endpoints
GET /api/v1/system/health
Health check.

GET /api/v1/audit-logs
Get audit logs.

GET /api/v1/webhooks
List webhooks.

POST /api/v1/uploads
Upload file.

19. Common Query Parameters
Parameter	Type	Description
page	integer	Page number (default: 1)
per_page	integer	Items per page (default: 20, max: 100)
sort	string	Sort field (e.g., "-created_at")
search	string	Search term
fields	string	Comma-separated fields
include	string	Related resources to include
20. Status Codes
Code	Description
200	Success
201	Created
204	No Content
400	Bad Request
401	Unauthorized
403	Forbidden
404	Not Found
409	Conflict
422	Validation Error
429	Rate Limited
500	Internal Server Error
Note: This is a condensed version. Full API specification with detailed request/response schemas is available in the complete API documentation.
