# DATABASE_SPEC

## Core Tables
users
roles
permissions
customers
customer_assets
employees
attendance
field_jobs
field_job_updates
workshop_tickets
workshop_updates
inventory_items
stock_movements
vendors
purchase_orders
quotes
invoices
payments
expenses
notifications
audit_logs
attachments

## Common Columns
id
uuid
created_at
updated_at
created_by
updated_by
deleted_at
is_active

## Relationships
Customer -> Assets (1:M)
Customer -> Field Jobs (1:M)
Customer -> Workshop Tickets (1:M)
Field Job -> Updates (1:M)
Workshop Ticket -> Updates (1:M)
Inventory -> Stock Movements (1:M)
