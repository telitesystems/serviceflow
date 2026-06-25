# API_SPEC

## Authentication
POST /api/v1/auth/login
POST /api/v1/auth/refresh
POST /api/v1/auth/logout

## Customers
GET /customers
POST /customers
GET /customers/{id}
PUT /customers/{id}
DELETE /customers/{id}

## Field Jobs
GET /field-jobs
POST /field-jobs
POST /field-jobs/{id}/assign
POST /field-jobs/{id}/updates
POST /field-jobs/{id}/close

## Workshop
GET /workshop
POST /workshop
POST /workshop/{id}/updates
POST /workshop/{id}/deliver

## Inventory
CRUD endpoints
Stock movement endpoints
Purchase endpoints

All endpoints require JWT and RBAC.
