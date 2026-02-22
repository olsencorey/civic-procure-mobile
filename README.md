# CivicProcure Mobile

> **Public-sector procurement tracker built with ASP.NET Core 8 Web API + React Native (TypeScript)**

![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet) ![React Native](https://img.shields.io/badge/React_Native-0.73-61DAFB?logo=react) ![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript) ![SQL Server](https://img.shields.io/badge/SQL_Server-2022-CC2927?logo=microsoftsqlserver) ![EF Core](https://img.shields.io/badge/EF_Core-8-512BD4)

---

## Overview

CivicProcure Mobile is a portfolio project that simulates a real-world **government procurement platform** — the kind of system that powers agencies like cities, counties, and school districts to manage vendor solicitations, contracts, and purchase requests from intake through approval.

The project mirrors the domain and technical stack found in platforms like **Sovra** (public-sector source-to-contract and transactional procurement). It was built to demonstrate:

- Clean **RESTful API design** with ASP.NET Core 8
- **Domain-driven business rules** (spend limits, status transitions, audit timestamps)
- **React Native mobile client** consuming a typed REST API
- **EF Core + SQL Server** relational data modeling with migrations
- Full **procurement lifecycle**: Solicitation → Contract Award → Purchase Request → Approval

---

## Architecture

```
┌─────────────────────────┐        ┌──────────────────────────────┐
│   React Native App      │◄──────►│  ASP.NET Core 8 Web API      │
│   (TypeScript + Axios)  │  REST  │  (Controllers + Service Layer)│
└─────────────────────────┘        └──────────────┬───────────────┘
                                                  │ EF Core
                                        ┌─────────▼──────────┐
                                        │   SQL Server DB     │
                                        │  (Agencies,         │
                                        │   Suppliers,        │
                                        │   Contracts,        │
                                        │   Solicitations,    │
                                        │   PurchaseRequests) │
                                        └────────────────────┘
```

---

## Domain Model

| Entity | Key Fields |
|---|---|
| **Agency** | Id, Name, Jurisdiction, ContactEmail |
| **Supplier** | Id, Name, Category, ActiveContractCount |
| **Contract** | Id, ContractNumber, SupplierId, AgencyId, StartDate, EndDate, Status, MaxValue, RemainingValue |
| **Solicitation** | Id, Title, AgencyId, OpenDate, CloseDate, Status, EstimatedValue, AwardedSupplierId |
| **PurchaseRequest** | Id, RequestNumber, AgencyId, ContractId, Description, Amount, Status, CreatedBy, CreatedAt, ApprovedAt |

### Procurement Lifecycle

```
Solicitation:   Draft → Open → Closed → Awarded
PurchaseRequest: Draft → Submitted → Approved / Rejected
```

**Business rules enforced in the API:**
- A purchase request amount cannot exceed the `RemainingValue` on its linked contract
- A solicitation cannot be awarded without selecting a supplier
- Approving a request decrements `RemainingValue` on the contract and stamps `ApprovedAt`
- Expired contracts cannot receive new purchase requests

---

## API Endpoints

### Agencies
| Method | Route | Description |
|---|---|---|
| GET | `/api/agencies` | List all agencies |
| GET | `/api/agencies/{id}` | Get agency by ID |

### Suppliers
| Method | Route | Description |
|---|---|---|
| GET | `/api/suppliers` | List suppliers (filter by category) |
| GET | `/api/suppliers/{id}` | Get supplier by ID |

### Contracts
| Method | Route | Description |
|---|---|---|
| GET | `/api/contracts` | List contracts (filter by agencyId, status) |
| GET | `/api/contracts/{id}` | Get contract detail |
| POST | `/api/contracts` | Create a new contract |

### Solicitations
| Method | Route | Description |
|---|---|---|
| GET | `/api/solicitations` | List solicitations (filter by agencyId, status) |
| GET | `/api/solicitations/{id}` | Get solicitation detail |
| POST | `/api/solicitations` | Create a new solicitation |
| POST | `/api/solicitations/{id}/award` | Award solicitation to a supplier |

### Purchase Requests
| Method | Route | Description |
|---|---|---|
| GET | `/api/purchase-requests` | List requests (filter by agencyId, status) |
| GET | `/api/purchase-requests/{id}` | Get request detail |
| POST | `/api/purchase-requests` | Create a draft request |
| POST | `/api/purchase-requests/{id}/submit` | Submit for approval |
| POST | `/api/purchase-requests/{id}/approve` | Approve request |
| POST | `/api/purchase-requests/{id}/reject` | Reject request |

---

## React Native App — Screens

| Screen | Description |
|---|---|
| **Agency Selector** | Mock auth — choose an agency to act as a buyer for |
| **Dashboard** | Summary cards: Open Solicitations, Active Contracts, My Requests |
| **Solicitations List** | Browse open solicitations with filters |
| **Solicitation Detail** | Title, dates, estimated value, status, supplier awarded |
| **Contracts List** | Active contracts with remaining spend and supplier info |
| **Contract Detail** | Full contract terms, linked purchase requests |
| **Create Purchase Request** | Form: description, amount, contract selection, justification |
| **My Requests** | List grouped by status with timeline (created → submitted → approved) |

---

## Tech Stack

### Backend
- ASP.NET Core 8 Web API
- Entity Framework Core 8 (Code-First, Migrations)
- SQL Server (LocalDB for dev)
- AutoMapper (Entity ↔ DTO mapping)
- FluentValidation
- Swagger / OpenAPI (via Swashbuckle)

### Mobile Frontend
- React Native 0.73 (TypeScript)
- React Navigation (Stack + Bottom Tabs)
- Axios (typed API client)
- React Hook Form
- React Native Paper (UI components)

---

## Project Structure

```
civic-procure-mobile/
├── api/                          # ASP.NET Core 8 Web API
│   ├── Controllers/
│   │   ├── AgenciesController.cs
│   │   ├── SuppliersController.cs
│   │   ├── ContractsController.cs
│   │   ├── SolicitationsController.cs
│   │   └── PurchaseRequestsController.cs
│   ├── Data/
│   │   ├── AppDbContext.cs
│   │   └── Migrations/
│   ├── DTOs/
│   ├── Models/
│   ├── Services/
│   └── Program.cs
└── mobile/                       # React Native App
    ├── src/
    │   ├── api/
    │   │   └── client.ts
    │   ├── screens/
    │   ├── components/
    │   ├── navigation/
    │   └── types/
    └── App.tsx
```

---

## Getting Started

### Prerequisites
- [.NET 8 SDK](https://dotnet.microsoft.com/download)
- [SQL Server LocalDB](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/sql-server-express-localdb)
- [Node.js 18+](https://nodejs.org)
- [React Native CLI](https://reactnative.dev/docs/environment-setup)
- Android Studio or Xcode (for emulator)

### Backend Setup

```bash
cd api
dotnet restore
dotnet ef database update
dotnet run
# API runs at https://localhost:7001
# Swagger UI at https://localhost:7001/swagger
```

### Mobile Setup

```bash
cd mobile
npm install
npx react-native start
# In a new terminal:
npx react-native run-android   # or run-ios
```

---

## Scenario Walkthrough

> A buyer at **Riverside County IT** needs to purchase 50 new laptops.

1. **Browse Solicitations** — buyer sees an open RFP for IT Hardware (Est. $120,000)
2. **View Active Contract** — an awarded IT Hardware contract with TechSupply Co. shows $45,000 remaining
3. **Create Purchase Request** — buyer submits a $32,500 request against the contract with justification
4. **Submit for Approval** — status moves from Draft → Submitted
5. **Approval** — request is approved, contract RemainingValue decrements to $12,500, ApprovedAt is stamped

---

## Sample API Response

```json
GET /api/purchase-requests/42

{
  "id": 42,
  "requestNumber": "PR-2026-042",
  "agencyName": "Riverside County IT",
  "contractNumber": "CTR-2025-018",
  "supplierName": "TechSupply Co.",
  "description": "50x laptop procurement — Q1 refresh",
  "amount": 32500.00,
  "status": "Approved",
  "createdBy": "corey.olsen",
  "createdAt": "2026-02-01T09:15:00Z",
  "submittedAt": "2026-02-01T09:22:00Z",
  "approvedAt": "2026-02-03T14:05:00Z"
}
```

---

## Author

**Corey Olsen**
Senior Full-Stack Developer — C# / .NET / React / React Native
[LinkedIn](https://www.linkedin.com/in/olsencorey) | [GitHub](https://github.com/olsencorey)

---

*This project was built as a portfolio piece to demonstrate ASP.NET Core Web API design, EF Core relational modeling, and React Native mobile development in a realistic public-sector procurement domain.*
