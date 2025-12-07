# Architecture Overview

This document provides an overview of the MyERP system architecture, design patterns, and key architectural decisions.

## System Architecture

MyERP follows a **modular monorepo architecture** with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────┐
│                    Client Layer                         │
├─────────────────┬──────────────────┬────────────────────┤
│  Web Frontend   │  Mobile App      │  External APIs     │
│  (Next.js)      │  (React Native)  │  (Webhooks, etc.)  │
└────────┬────────┴────────┬─────────┴──────────┬─────────┘
         │                 │                    │
         └─────────────────┼────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────┐
│                  API Gateway Layer                      │
│              (Express.js Backend)                       │
├─────────────────────────────────────────────────────────┤
│  • Authentication & Authorization                       │
│  • Request Validation                                   │
│  • Module Access Control                                │
│  • Rate Limiting                                        │
└──────────────────────────┬──────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────┐
│                  Business Logic Layer                   │
├──────────────┬──────────────┬──────────────┬────────────┤
│   CBS        │   Member     │   HRM        │   Other    │
│   Module     │   Module     │   Module     │   Modules  │
└──────┬───────┴──────┬───────┴──────┬───────┴──────┬─────┘
       │              │              │              │
┌──────▼──────────────▼──────────────▼──────────────▼─────┐
│              Repository/Data Access Layer               │
│                    (Prisma ORM)                         │
└──────────────────────────┬──────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────┐
│                    Database Layer                       │
│                   (PostgreSQL)                          │
└─────────────────────────────────────────────────────────┘
```

## Monorepo Structure

MyERP uses **pnpm workspaces** to manage a monorepo:

```
MyERP/
├── apps/
│   ├── backend/          # Express.js API server
│   ├── frontend-web/     # Next.js web application
│   └── mobile-member/    # React Native mobile app
├── packages/
│   ├── db-schema/        # Prisma schema & migrations
│   └── shared-types/     # Shared TypeScript types
├── docs/                 # Documentation
└── scripts/              # Utility scripts
```

### Package Dependencies

```
apps/backend ──┐
               ├──> packages/db-schema
               └──> packages/shared-types

apps/frontend-web ──┐
                    ├──> packages/shared-types
                    └──> (API calls to backend)

apps/mobile-member ──┐
                     ├──> packages/shared-types
                     └──> (API calls to backend)
```

## Design Patterns

### 1. Controller-Service-Repository Pattern

The backend follows a layered architecture:

```
Controller (Route Handler)
    ↓
Service (Business Logic)
    ↓
Repository (Data Access)
    ↓
Database (Prisma)
```

**Example:**
```typescript
// Controller
router.post('/members', async (req, res) => {
  const member = await memberService.create(req.body);
  res.json(member);
});

// Service
class MemberService {
  async create(data: CreateMemberDto) {
    // Business logic
    return await memberRepository.create(data);
  }
}

// Repository
class MemberRepository {
  async create(data: CreateMemberDto) {
    return await prisma.member.create({ data });
  }
}
```

### 2. Multi-Tenancy Pattern

**Tenant Isolation:**
- All data is scoped by `cooperativeId` (tenant ID)
- Middleware automatically filters queries by tenant
- Users can only access their cooperative's data

**Implementation:**
```typescript
// Middleware adds tenant context
req.tenantId = user.cooperativeId;

// Repository automatically scopes queries
const members = await prisma.member.findMany({
  where: { cooperativeId: req.tenantId }
});
```

### 3. Module-Based Architecture

**Module System:**
- Each feature is a module (CBS, HRM, DMS, etc.)
- Modules can be enabled/disabled per subscription plan
- Middleware checks module access before route execution

**Implementation:**
```typescript
// Module middleware
router.use('/hrm', isModuleEnabled('hrm'));

// Middleware checks subscription
function isModuleEnabled(module: string) {
  return async (req, res, next) => {
    const plan = await getSubscriptionPlan(req.tenantId);
    if (!plan.enabledModules.includes(module)) {
      return res.status(403).json({ error: 'Module not enabled' });
    }
    next();
  };
}
```

### 4. Repository Pattern

**Data Access Abstraction:**
- All database operations go through repositories
- Easy to mock for testing
- Centralized query logic

## Key Components

### Backend (`apps/backend`)

**Structure:**
```
apps/backend/
├── src/
│   ├── routes/          # API route definitions
│   ├── controllers/     # Request handlers
│   ├── services/        # Business logic
│   ├── repositories/    # Data access
│   ├── middleware/      # Express middleware
│   ├── lib/             # Utilities
│   └── types/           # TypeScript types
├── e2e/                 # End-to-end tests
└── scripts/             # Utility scripts
```

**Key Features:**
- RESTful API design
- JWT authentication
- Role-based access control (RBAC)
- Request validation
- Error handling
- Logging and monitoring

### Frontend (`apps/frontend-web`)

**Structure:**
```
apps/frontend-web/
├── src/
│   ├── app/             # Next.js app router pages
│   ├── components/      # React components
│   ├── features/        # Feature-based modules
│   ├── lib/             # Utilities and API client
│   └── hooks/           # Custom React hooks
```

**Key Features:**
- Server-side rendering (SSR)
- Client-side routing
- Context API for state management
- Tailwind CSS for styling
- Type-safe API calls

### Database Schema (`packages/db-schema`)

**Structure:**
```
packages/db-schema/
├── prisma/
│   ├── schema.prisma    # Database schema
│   └── migrations/      # Migration files
└── src/
    └── client.ts        # Prisma client export
```

**Key Features:**
- Centralized schema management
- Version-controlled migrations
- Type-safe database access
- Seed scripts for development

## Data Flow

### Request Flow

1. **Client Request** → Frontend/Mobile app makes API call
2. **API Gateway** → Express.js receives request
3. **Authentication** → JWT token validated
4. **Authorization** → RBAC checks permissions
5. **Module Check** → Verify module is enabled
6. **Validation** → Request data validated
7. **Service Layer** → Business logic executed
8. **Repository** → Database query executed
9. **Response** → Data returned to client

### Multi-Tenancy Flow

1. User authenticates → JWT contains `cooperativeId`
2. Middleware extracts `cooperativeId` from token
3. All queries automatically filtered by `cooperativeId`
4. Data isolation maintained at database level

## Security Architecture

### Authentication
- JWT-based authentication
- Token stored in HTTP-only cookies (web) or secure storage (mobile)
- Refresh token mechanism

### Authorization
- Role-Based Access Control (RBAC)
- Permission-based fine-grained access
- Module-level access control

### Data Security
- Tenant isolation at database level
- Input validation and sanitization
- SQL injection prevention (Prisma)
- XSS protection
- CSRF protection

## Scalability Considerations

### Horizontal Scaling
- Stateless API design (JWT tokens)
- Database connection pooling
- Load balancer ready

### Performance Optimization
- Database indexing
- Query optimization
- Caching strategies (can be added)
- Pagination for large datasets

### Database Design
- Proper indexing on foreign keys
- Composite indexes for common queries
- Soft deletes for audit trails

## Technology Choices

### Why pnpm?
- Faster installs (hard linking)
- Better disk space usage
- Strict dependency resolution
- Workspace support

### Why Prisma?
- Type-safe database access
- Migration management
- Great developer experience
- Auto-generated types

### Why Next.js?
- Server-side rendering
- API routes (if needed)
- File-based routing
- Great performance

### Why PostgreSQL?
- ACID compliance
- JSON support
- Full-text search
- Robust and mature

## Development Workflow

1. **Feature Development**
   - Create feature branch
   - Implement in appropriate module
   - Write tests
   - Submit PR

2. **Database Changes**
   - Update Prisma schema
   - Generate migration
   - Test migration
   - Commit migration file

3. **API Changes**
   - Update route definitions
   - Update service layer
   - Update types in shared-types
   - Update frontend API client

## Related Documentation

- [Development Guide](Development)
- [API Reference](API-Reference)
- [Database Schema](Database-Schema)
- [Module System](Modules/)

---

**Last Updated**: 2025-12-07
