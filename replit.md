# replit.md

## Overview

This is a lead management platform that connects service businesses with potential customers. The system allows businesses to register, receive qualified leads, and manage their customer pipeline. Administrators can oversee all businesses and assign leads. The platform features a public-facing landing page where customers can submit service requests, and a dashboard for businesses to track and manage their leads.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript, using Vite as the build tool
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack React Query for server state management and caching
- **UI Components**: shadcn/ui component library built on Radix UI primitives
- **Styling**: Tailwind CSS with custom CSS variables for theming
- **Form Handling**: React Hook Form with Zod validation

### Backend Architecture
- **Runtime**: Node.js with Express
- **Language**: TypeScript with ESM modules
- **API Design**: RESTful endpoints with typed route definitions in shared/routes.ts
- **Build**: esbuild for production bundling with selective dependency bundling for faster cold starts

### Data Storage
- **Database**: PostgreSQL via Drizzle ORM
- **Schema Location**: shared/schema.ts contains all table definitions
- **Migrations**: Drizzle Kit with `db:push` command for schema synchronization
- **Session Storage**: PostgreSQL-backed sessions via connect-pg-simple

### Authentication
- **Strategy**: Passport.js with local username/password strategy
- **Password Security**: scrypt hashing with random salts
- **Session Management**: Express sessions with 30-day cookie expiration
- **Role-Based Access**: Users have roles (admin, business) that control dashboard access

### Project Structure
```
├── client/           # React frontend
│   └── src/
│       ├── components/  # UI components (shadcn/ui)
│       ├── hooks/       # Custom React hooks
│       ├── pages/       # Route components
│       └── lib/         # Utilities
├── server/           # Express backend
│   ├── auth.ts       # Authentication setup
│   ├── db.ts         # Database connection
│   ├── routes.ts     # API route handlers
│   └── storage.ts    # Data access layer
├── shared/           # Shared code between client/server
│   ├── schema.ts     # Drizzle database schema
│   └── routes.ts     # API route type definitions
└── migrations/       # Database migrations
```

### Key Design Patterns
- **Type Safety**: Zod schemas shared between frontend and backend for validation
- **Storage Interface**: IStorage interface abstracts database operations for testability
- **Path Aliases**: TypeScript paths configured for @/, @shared/, and @assets/

## External Dependencies

### Database
- **PostgreSQL**: Primary database, connection via DATABASE_URL environment variable
- **Drizzle ORM**: Type-safe database queries and schema management

### Authentication & Security
- **Passport.js**: Authentication middleware
- **express-session**: Session management
- **connect-pg-simple**: PostgreSQL session store
- **SESSION_SECRET**: Required environment variable for session encryption

### UI Libraries
- **Radix UI**: Accessible component primitives (dialogs, dropdowns, forms, etc.)
- **Tailwind CSS**: Utility-first styling
- **Lucide React**: Icon library
- **class-variance-authority**: Component variant management

### Build & Development
- **Vite**: Development server with HMR
- **esbuild**: Production bundling for server
- **@replit/vite-plugin-***: Replit-specific development plugins

### Environment Variables Required
- `DATABASE_URL`: PostgreSQL connection string
- `SESSION_SECRET`: Secret key for session encryption