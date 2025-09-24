# Overview

ShippyGo is a comprehensive shipping management platform built as a full-stack web application. The platform serves as an intermediary between users and multiple shipping carriers (DHL, UPS, FedEx, TNT, GLS, SDA, BRT), providing rate comparison, shipment creation, tracking, and management capabilities. The application features an Italian-focused interface with multi-carrier integration for both domestic and international shipping.

The system is designed to simplify shipping operations for businesses by offering competitive rates, automated processes, and real-time tracking across multiple carriers through a unified interface.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
The client-side application is built using React with TypeScript, leveraging modern development patterns:

- **React Router**: Uses Wouter for lightweight routing with conditional route rendering based on authentication state
- **State Management**: TanStack Query for server state management and caching, with custom hooks for authentication and API interactions
- **UI Framework**: Shadcn/ui component library built on Radix UI primitives with Tailwind CSS for styling
- **Form Handling**: React Hook Form with Zod schema validation for type-safe form processing
- **Build System**: Vite for development and production builds with TypeScript support

## Backend Architecture
The server follows a REST API architecture using Express.js:

- **Framework**: Express.js with TypeScript for type safety
- **Authentication**: Replit Auth integration using OpenID Connect with Passport.js strategy
- **Session Management**: Express sessions stored in PostgreSQL using connect-pg-simple
- **API Design**: RESTful endpoints with consistent error handling and request/response logging
- **Data Access**: Storage abstraction layer implementing repository pattern for database operations

## Database Design
PostgreSQL database with Drizzle ORM for type-safe database operations:

- **Schema Management**: Drizzle Kit for migrations and schema synchronization
- **Core Tables**: Users, carriers, shipments, tracking events, shipping rates, and sessions
- **Relationships**: Proper foreign key relationships between shipments, carriers, and tracking events
- **Data Types**: Uses appropriate PostgreSQL types including UUID, JSONB, and timestamp with timezone

## Authentication & Authorization
Integrated authentication system using Replit's OAuth provider:

- **OAuth Flow**: OpenID Connect integration with automatic user provisioning
- **Session Security**: Secure HTTP-only cookies with configurable TTL
- **User Management**: Automatic user creation and profile synchronization
- **Route Protection**: Middleware-based authentication checks for protected endpoints

## API Structure
RESTful API design with clear resource organization:

- **Authentication Routes**: `/api/auth/*` for user authentication and profile management
- **Carrier Operations**: `/api/carriers` for carrier information and availability
- **Shipment Management**: `/api/shipments` for CRUD operations on shipments
- **Rate Comparison**: `/api/rates` for getting shipping quotes from multiple carriers
- **Tracking Services**: `/api/tracking` for shipment status and event tracking

## Configuration Management
Environment-based configuration with validation:

- **Database**: PostgreSQL connection via DATABASE_URL with connection pooling
- **Authentication**: Replit-specific environment variables for OAuth configuration
- **Session Security**: Configurable session secrets and cookie settings
- **Development Tools**: Replit-specific development plugins and error handling

# External Dependencies

## Database Services
- **Neon Database**: PostgreSQL-compatible serverless database using `@neondatabase/serverless`
- **Connection Pooling**: Built-in connection pooling for optimal database performance

## Authentication Provider
- **Replit Auth**: OAuth 2.0/OpenID Connect integration for user authentication
- **Session Storage**: PostgreSQL-backed session management with automatic cleanup

## UI Component Libraries
- **Radix UI**: Accessible, unstyled UI primitives for complex components
- **Tailwind CSS**: Utility-first CSS framework for responsive design
- **Lucide React**: Icon library for consistent iconography

## Development Tools
- **Replit Platform**: Integrated development environment with hot reloading
- **Vite**: Fast build tool with TypeScript support and development server
- **ESBuild**: Fast JavaScript bundler for production builds

## Runtime Dependencies
- **React Ecosystem**: React 18 with hooks, React DOM, and React Router alternative (Wouter)
- **Form Libraries**: React Hook Form with Zod validation for type-safe forms
- **HTTP Client**: Fetch API with custom request wrapper for API communication
- **Date Handling**: date-fns for date manipulation and formatting