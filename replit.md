# Overview

This is a detective-style interactive fiction game built as a full-stack web application. The project creates an immersive mystery-solving experience where players make choices, collect evidence, investigate characters, and track their progress through a branching narrative. The game is inspired by Duskwood-style detective games with a dark, atmospheric theme.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React with TypeScript using Vite as the build tool
- **UI Library**: Shadcn/ui components built on Radix UI primitives for accessible, customizable components
- **Styling**: Tailwind CSS with custom dark theme variables and design tokens
- **State Management**: Custom React hooks for game state management with localStorage persistence
- **Data Fetching**: TanStack Query for server state management and API interactions
- **Routing**: Wouter for lightweight client-side routing

## Backend Architecture
- **Runtime**: Node.js with TypeScript
- **Framework**: Express.js for REST API endpoints
- **Storage**: In-memory storage with interface design for future database integration
- **Development**: Vite middleware integration for seamless development experience

## Game Data Structure
- **Scenes**: Structured narrative elements with messages, choices, and consequences
- **Evidence System**: Collectible items with detailed analysis and categorization
- **Character Profiles**: Suspect tracking with suspicion levels and investigation notes
- **Progress Tracking**: Choice history, evidence collection, and game completion metrics

## Database Schema (Future)
- **PostgreSQL**: Configured with Drizzle ORM for type-safe database operations
- **Game States Table**: Stores player progress, choices, evidence, and investigation notes
- **JSON Fields**: Complex game data stored as JSON for flexibility

## Development Tools
- **TypeScript**: Full type safety across client, server, and shared code
- **ESBuild**: Fast bundling for production builds
- **Hot Module Replacement**: Instant development feedback
- **Path Aliases**: Clean import paths with @ and @shared prefixes

# External Dependencies

## UI Components
- **Radix UI**: Comprehensive set of accessible component primitives
- **Lucide React**: Icon library for consistent iconography
- **Class Variance Authority**: Type-safe component variant management

## Data Management
- **Drizzle ORM**: Type-safe PostgreSQL ORM with schema validation
- **Zod**: Runtime type validation and schema generation
- **TanStack Query**: Powerful data synchronization and caching

## Database
- **Neon Database**: Serverless PostgreSQL configured for production
- **Connect PG Simple**: Session storage for PostgreSQL

## Development
- **Vite**: Fast build tool with HMR and development plugins
- **Replit Plugins**: Development banner, cartographer, and error overlay for enhanced Replit experience

## Styling
- **Tailwind CSS**: Utility-first CSS framework
- **PostCSS**: CSS processing with autoprefixer
- **Google Fonts**: Custom typography with Inter, Orbitron, and JetBrains Mono

## Game Assets
- **Image Assets**: Stored in attached_assets directory for scenes, characters, and evidence
- **Font Loading**: Optimized web font loading for game atmosphere