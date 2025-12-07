# Development Guide

This guide covers development workflows, best practices, and conventions for contributing to MyERP.

## Development Workflow

### 1. Setting Up Your Development Environment

See [Getting Started](Getting-Started) for initial setup instructions.

### 2. Branch Strategy

We use a feature branch workflow:

```
main (production-ready)
  ├── develop (integration branch)
  │   ├── feature/feature-name
  │   ├── bugfix/bug-name
  │   └── hotfix/critical-fix
  └── upgrade/upgrade-name (major upgrades)
```

**Branch Naming:**
- `feature/description` - New features
- `bugfix/description` - Bug fixes
- `hotfix/description` - Critical production fixes
- `upgrade/description` - Major version upgrades

### 3. Making Changes

1. **Create a branch:**
   ```bash
   git checkout -b feature/my-new-feature
   ```

2. **Make your changes:**
   - Write code following [Code Style Guide](Code-Style)
   - Add tests for new functionality
   - Update documentation if needed

3. **Test your changes:**
   ```bash
   # Run linting
   pnpm lint
   
   # Run type checking
   pnpm type-check
   
   # Run tests
   pnpm test
   
   # Run E2E tests (backend)
   cd apps/backend
   pnpm test:e2e
   ```

4. **Commit your changes:**
   ```bash
   git add .
   git commit -m "feat: add new feature description"
   ```
   
   See [Git Workflow](Git-Workflow) for commit message conventions.

5. **Push and create PR:**
   ```bash
   git push origin feature/my-new-feature
   ```
   
   Then create a Pull Request on GitHub.

## Code Style

### TypeScript

**General Rules:**
- Use TypeScript strict mode
- Prefer `interface` over `type` for object shapes
- Use explicit return types for functions
- Avoid `any` - use `unknown` if type is truly unknown

**Example:**
```typescript
// Good
interface User {
  id: string;
  name: string;
  email: string;
}

function getUser(id: string): Promise<User> {
  return userRepository.findById(id);
}

// Bad
function getUser(id: any): any {
  return userRepository.findById(id);
}
```

### Naming Conventions

**Files:**
- Components: `PascalCase.tsx` (e.g., `UserProfile.tsx`)
- Utilities: `camelCase.ts` (e.g., `formatDate.ts`)
- Constants: `UPPER_SNAKE_CASE.ts` (e.g., `API_ENDPOINTS.ts`)

**Variables and Functions:**
- `camelCase` for variables and functions
- `PascalCase` for classes and components
- `UPPER_SNAKE_CASE` for constants

**Database:**
- Tables: `PascalCase` (e.g., `Member`, `LoanApplication`)
- Fields: `camelCase` (e.g., `firstName`, `createdAt`)

### Code Organization

**Backend Structure:**
```
src/
├── routes/          # Route definitions
├── controllers/     # Request handlers
├── services/        # Business logic
├── repositories/    # Data access
├── middleware/      # Express middleware
├── lib/             # Utilities
└── types/           # TypeScript types
```

**Frontend Structure:**
```
src/
├── app/             # Next.js pages
├── components/      # Reusable components
│   ├── ui/          # Basic UI components
│   └── features/    # Feature-specific components
├── features/        # Feature modules
│   └── module-name/
│       ├── components/
│       ├── hooks/
│       └── utils/
├── lib/             # Utilities and API client
└── hooks/           # Shared hooks
```

## Testing

### Unit Tests

**Backend:**
```typescript
// Example test
import { describe, it, expect } from 'vitest';
import { calculateEMI } from './emi';

describe('calculateEMI', () => {
  it('should calculate EMI correctly', () => {
    const emi = calculateEMI(100000, 12, 10);
    expect(emi).toBeCloseTo(8791.59, 2);
  });
});
```

**Frontend:**
```typescript
import { render, screen } from '@testing-library/react';
import { UserProfile } from './UserProfile';

describe('UserProfile', () => {
  it('renders user name', () => {
    render(<UserProfile name="John Doe" />);
    expect(screen.getByText('John Doe')).toBeInTheDocument();
  });
});
```

### E2E Tests

**Backend E2E (Playwright):**
```typescript
import { test, expect } from '@playwright/test';

test('create member', async ({ request }) => {
  const response = await request.post('/api/members', {
    data: {
      firstName: 'John',
      lastName: 'Doe',
      email: 'john@example.com'
    }
  });
  
  expect(response.ok()).toBeTruthy();
  const member = await response.json();
  expect(member.firstName).toBe('John');
});
```

### Running Tests

```bash
# All tests
pnpm test

# Backend only
pnpm --filter backend test

# Frontend only
pnpm --filter frontend-web test

# E2E tests
cd apps/backend
pnpm test:e2e

# E2E with UI
pnpm test:e2e:ui
```

## Database Changes

### Creating Migrations

1. **Update Prisma schema:**
   ```prisma
   model NewModel {
     id        String   @id @default(cuid())
     name      String
     createdAt DateTime @default(now())
   }
   ```

2. **Create migration:**
   ```bash
   cd packages/db-schema
   pnpm prisma migrate dev --name add_new_model
   ```

3. **Generate Prisma client:**
   ```bash
   pnpm prisma generate
   ```

4. **Test migration:**
   ```bash
   # Test on development database
   pnpm prisma migrate deploy
   ```

### Migration Best Practices

- Always test migrations on a copy of production data
- Never delete migration files
- Use descriptive migration names
- Review generated SQL before committing
- Consider data migration scripts for complex changes

## API Development

### Adding New Endpoints

1. **Define route:**
   ```typescript
   // apps/backend/src/routes/members.ts
   router.post('/members', 
     authenticate,
     validate(createMemberSchema),
     memberController.create
   );
   ```

2. **Create controller:**
   ```typescript
   // apps/backend/src/controllers/memberController.ts
   export const create = async (req: Request, res: Response) => {
     const member = await memberService.create(req.body);
     res.status(201).json(member);
   };
   ```

3. **Implement service:**
   ```typescript
   // apps/backend/src/services/memberService.ts
   export const create = async (data: CreateMemberDto) => {
     // Business logic
     return await memberRepository.create(data);
   };
   ```

4. **Update types:**
   ```typescript
   // packages/shared-types/src/index.ts
   export interface CreateMemberDto {
     firstName: string;
     lastName: string;
     email: string;
   }
   ```

### API Versioning

Currently, APIs are not versioned. If needed in the future:
- Use URL versioning: `/api/v1/members`
- Or header versioning: `Accept: application/vnd.myerp.v1+json`

## Frontend Development

### Adding New Pages

1. **Create page file:**
   ```typescript
   // apps/frontend-web/src/app/members/page.tsx
   export default function MembersPage() {
     return <div>Members Page</div>;
   }
   ```

2. **Add navigation link:**
   ```typescript
   // Update navigation component
   <Link href="/members">Members</Link>
   ```

### Component Development

**Component Structure:**
```typescript
// components/UserCard.tsx
interface UserCardProps {
  user: User;
  onEdit?: (user: User) => void;
}

export function UserCard({ user, onEdit }: UserCardProps) {
  return (
    <div className="user-card">
      <h3>{user.name}</h3>
      {onEdit && <button onClick={() => onEdit(user)}>Edit</button>}
    </div>
  );
}
```

### State Management

- Use React Context API for global state
- Use local state for component-specific state
- Consider Zustand or Redux for complex state (if needed)

## Debugging

### Backend Debugging

**VS Code Launch Configuration:**
```json
{
  "type": "node",
  "request": "launch",
  "name": "Debug Backend",
  "runtimeExecutable": "pnpm",
  "runtimeArgs": ["dev"],
  "cwd": "${workspaceFolder}/apps/backend"
}
```

**Console Logging:**
```typescript
import logger from './lib/logger';

logger.info('Processing request', { userId: req.user.id });
logger.error('Error occurred', { error });
```

### Frontend Debugging

- Use React DevTools browser extension
- Use Next.js built-in error overlay
- Check browser console for errors
- Use `console.log` sparingly (remove before committing)

## Performance Considerations

### Backend

- Use database indexes for frequently queried fields
- Implement pagination for list endpoints
- Use `select` to limit returned fields
- Avoid N+1 queries (use `include` or `select`)

### Frontend

- Use Next.js Image component for images
- Implement code splitting
- Lazy load heavy components
- Optimize bundle size

## Documentation

### Code Documentation

**JSDoc Comments:**
```typescript
/**
 * Calculates the EMI (Equated Monthly Installment) for a loan.
 * 
 * @param principal - The loan principal amount
 * @param tenureMonths - Loan tenure in months
 * @param annualRate - Annual interest rate (as percentage)
 * @returns The monthly EMI amount
 */
export function calculateEMI(
  principal: number,
  tenureMonths: number,
  annualRate: number
): number {
  // Implementation
}
```

### Updating Documentation

- Update relevant wiki pages
- Update inline code comments
- Update API documentation
- Update README if needed

## Common Tasks

### Adding a New Module

1. Update Prisma schema with new models
2. Create migration
3. Add module to subscription plan types
4. Create routes, controllers, services, repositories
5. Add module check middleware
6. Update frontend with module UI
7. Add tests

### Adding a New Field to Existing Model

1. Update Prisma schema
2. Create migration
3. Update TypeScript types
4. Update API DTOs
5. Update frontend forms/components
6. Update tests

## Resources

- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Next.js Documentation](https://nextjs.org/docs)
- [Prisma Documentation](https://www.prisma.io/docs)
- [React Documentation](https://react.dev)
- [Express.js Guide](https://expressjs.com/en/guide/routing.html)

## Getting Help

- Check existing documentation
- Search GitHub issues
- Ask in team chat (if available)
- Create a new issue for bugs

---

**Last Updated**: 2025-12-07
