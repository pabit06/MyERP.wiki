# Getting Started with MyERP

This guide will help you get MyERP up and running on your local development environment.

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js**: >= 18.0.0 ([Download](https://nodejs.org/))
- **pnpm**: >= 8.0.0 ([Installation Guide](https://pnpm.io/installation))
- **PostgreSQL**: >= 14.0 ([Download](https://www.postgresql.org/download/))
- **Git**: Latest version ([Download](https://git-scm.com/))

### Verify Installation

```bash
node --version    # Should be >= 18.0.0
pnpm --version    # Should be >= 8.0.0
psql --version    # Should show PostgreSQL version
git --version     # Should show Git version
```

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/pabit06/MyERP.git
cd MyERP
```

### 2. Install Dependencies

```bash
pnpm install
```

This will install all dependencies for the monorepo, including:
- Backend dependencies
- Frontend dependencies
- Mobile app dependencies
- Shared package dependencies

### 3. Environment Setup

#### Backend Environment

1. Copy the example environment file:
   ```bash
   cp apps/backend/env.example apps/backend/.env
   ```

2. Edit `apps/backend/.env` and configure:
   ```env
   DATABASE_URL="postgresql://username:password@localhost:5432/myerp?schema=public"
   JWT_SECRET="your-secret-key-here"
   JWT_EXPIRES_IN="7d"
   PORT=4000
   NODE_ENV="development"
   ```

#### Frontend Environment

1. Copy the example environment file:
   ```bash
   cp apps/frontend-web/.env.example apps/frontend-web/.env.local
   ```

2. Edit `apps/frontend-web/.env.local`:
   ```env
   NEXT_PUBLIC_API_URL=http://localhost:4000
   ```

#### Database Schema Environment

1. Copy the example environment file:
   ```bash
   cp packages/db-schema/env.example packages/db-schema/.env
   ```

2. Edit `packages/db-schema/.env`:
   ```env
   DATABASE_URL="postgresql://username:password@localhost:5432/myerp?schema=public"
   ```

### 4. Database Setup

#### Start PostgreSQL

**Windows:**
```powershell
# Start PostgreSQL service
Start-Service postgresql-x64-16
```

**macOS/Linux:**
```bash
# Using Homebrew (macOS)
brew services start postgresql

# Using systemd (Linux)
sudo systemctl start postgresql
```

#### Create Database

```bash
# Connect to PostgreSQL
psql -U postgres

# Create database
CREATE DATABASE myerp;

# Exit psql
\q
```

#### Run Migrations

```bash
# Generate Prisma Client
pnpm --filter db-schema generate

# Run migrations
pnpm --filter db-schema migrate

# (Optional) Seed the database
cd packages/db-schema
pnpm seed
```

### 5. Start Development Servers

#### Option 1: Run All Apps (Recommended)

```bash
pnpm dev
```

This will start:
- Backend server on `http://localhost:4000`
- Frontend web app on `http://localhost:3000`

#### Option 2: Run Individual Apps

**Backend:**
```bash
cd apps/backend
pnpm dev
```

**Frontend:**
```bash
cd apps/frontend-web
pnpm dev
```

**Mobile App:**
```bash
cd apps/mobile-member
pnpm dev
```

## Verify Installation

### 1. Check Backend

Open your browser or use curl:
```bash
curl http://localhost:4000/health
```

You should see a health check response.

### 2. Check Frontend

Open `http://localhost:3000` in your browser. You should see the MyERP login page.

### 3. Check Database Connection

```bash
cd packages/db-schema
pnpm prisma studio
```

This opens Prisma Studio where you can view and edit your database.

## Initial Setup

### 1. Create System Admin

```bash
cd apps/backend
pnpm tsx scripts/create-system-admin.ts
```

Follow the prompts to create your first admin user.

### 2. Register a Cooperative

```bash
cd apps/backend
pnpm tsx scripts/register-cooperative.ts
```

This creates a test cooperative with a default subscription plan.

### 3. Login

1. Go to `http://localhost:3000`
2. Login with your admin credentials
3. You should see the dashboard

## Common Issues

### Database Connection Failed

**Problem**: Cannot connect to PostgreSQL

**Solutions**:
1. Verify PostgreSQL is running:
   ```bash
   # Windows
   Get-Service | Where-Object {$_.Name -like "*postgres*"}
   
   # macOS/Linux
   sudo systemctl status postgresql
   ```

2. Check connection string in `.env` files
3. Verify database exists:
   ```bash
   psql -U postgres -l
   ```

### Port Already in Use

**Problem**: Port 3000 or 4000 is already in use

**Solutions**:
1. Find and kill the process:
   ```bash
   # Windows
   netstat -ano | findstr :4000
   taskkill /PID <PID> /F
   
   # macOS/Linux
   lsof -ti:4000 | xargs kill
   ```

2. Or change the port in `.env` files

### Prisma Client Not Generated

**Problem**: `@prisma/client` not found

**Solution**:
```bash
pnpm --filter db-schema generate
```

### Module Not Found Errors

**Problem**: Import errors for shared packages

**Solution**:
```bash
# Rebuild all packages
pnpm install
pnpm --filter db-schema generate
```

## Next Steps

Now that you have MyERP running:

1. **[Read the Architecture Guide](Architecture)** - Understand the system design
2. **[Explore the Modules](Modules/)** - Learn about each module
3. **[Review the API Reference](API-Reference)** - Understand the API endpoints
4. **[Check the Development Guide](Development)** - Learn development best practices

## Additional Resources

- [Database Setup Guide](../../docs/DATABASE_SETUP.md)
- [CI/CD Setup](../../docs/ci-cd/CICD_SETUP.md)
- [Project Documentation](../../docs/)

## Getting Help

- **Documentation**: Check the [docs](../../docs/) directory
- **Issues**: [GitHub Issues](https://github.com/pabit06/MyERP/issues)
- **Wiki**: Browse other wiki pages

---

**Last Updated**: 2025-12-07
