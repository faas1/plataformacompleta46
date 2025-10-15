# ExecutiveAI Pro - Plataforma SaaS de IA para Negócios

## Overview
ExecutiveAI Pro is a SaaS platform designed for businesses, integrating two core applications: ExecutiveAI Pro (CRM/Management) and a Billing Platform. It aims to provide comprehensive business analysis, client management, financial tracking, and automation capabilities. The platform features an executive dashboard, Google Calendar synchronization, a Notion-style workspace, and secure JWT authentication with multi-tenancy. The billing platform integrates with Pluggy.ai for open banking, offering financial dashboards, expense analysis, and a robust dual-write system for attachments to ensure data redundancy and offline functionality. The project emphasizes a 0-credit setup and export process for Replit users.

## User Preferences
I prefer iterative development, so please ask before making major architectural changes or decisions. I appreciate clear and concise communication. When providing explanations, focus on the "why" behind a decision, not just the "what." I prefer to use direct shell commands for setup rather than relying on automated agent setups in platforms like Replit. Ensure that any credentials or sensitive information are handled securely and configured directly within the application's interface, rather than hardcoding or using platform-specific secret management that might hinder portability. Do not make changes to the `.git` folder or attempt to fix `git index.lock` issues without explicit instructions.

## System Architecture
The platform is composed of two integrated systems:
1.  **ExecutiveAI Pro (CRM/Management):**
    *   **Dashboard Executivo:** Business and client analysis.
    *   **Google Calendar:** Event and meeting synchronization.
    *   **Workspace:** Notion-style editor with pages, databases, and Kanban boards.
    *   **Authentication:** JWT-based, supporting multi-tenancy.
    *   **Database:** Primarily Supabase (PostgreSQL).

2.  **Plataforma de Faturamento (Billing Platform):**
    *   **Banking Connection:** Integrates with Pluggy.ai for Open Banking.
    *   **Financial Dashboard:** Displays transactions and credit card invoices.
    *   **Expense Analysis:** Provides projections and insights.
    *   **Attachment Upload:** Supports receipts and invoices with a dual-write mechanism.
    *   **Databases:** Local PostgreSQL (Replit) for primary billing data and Supabase for redundant storage and specific features.

**Technical Implementations and Design:**
*   **Frontend:** React-based application located in `src/`.
*   **Backend:** Express.js server located in `server/`.
*   **Shared Code:** Common utilities and Drizzle schema defined in `shared/`.
*   **UI/UX:** Premium dark theme by default, with consistent dark header backgrounds across all pages for improved visibility and branding (Nexus logo).
*   **Database ORM:** Drizzle ORM is used for database schema definition and interactions.
*   **Module Bundler:** Vite is used for development with Hot Module Replacement (HMR) configured for Replit's proxy.
*   **Deployment:** Configured for VM (stateful server) on Replit, using `npm run build` for build and `npm start` for running.
*   **Security:** AES-256-GCM encryption is used for credentials, making the application production-ready. SQL-level `gen_random_uuid()` is used for UUID generation to prevent server hangs during module loading.
*   **Onboarding System:** Comprehensive interactive tour system using react-joyride with centralized state management (TourManager), premium dark/gold styling, covering all 7 main pages with auto-start on first visit and manual trigger via floating help button.

**Dual-Write Architecture (Attachments):**
*   **Purpose:** Ensures data redundancy and graceful degradation for file uploads and manual entries.
*   **Mechanism:** When a file is uploaded (`/api/attachments/upload`) or a manual entry is made (`/api/files/manual`), data is simultaneously saved to:
    1.  The local PostgreSQL database (Replit) in `files` and `attachments` tables.
    2.  Supabase (cloud) in the `files` table (if configured).
*   **Data Retrieval:** The attachments page combines data from both local PostgreSQL and Supabase.
*   **Benefits:** Data redundancy, continued functionality even if Supabase is unavailable, and automatic synchronization.

**Database Schema:**
*   **Local PostgreSQL (Replit):**
    *   `pluggy_items`, `pluggy_config`, `cached_transactions`, `cached_invoices`, `cache_metadata`, `attachments`, `files`, `transaction_attachments`, `supabase_config`, `n8n_config`.
*   **Supabase (PostgreSQL External):**
    *   `workspace_pages`, `workspace_databases`, `workspace_boards`.

## External Dependencies
*   **PostgreSQL:** Primary database for the billing platform and local data storage.
*   **Supabase:** External PostgreSQL database service used for the Workspace, CRM, client data, and as a redundant store for attachments.
*   **Pluggy.ai:** Open Banking API for connecting to bank accounts and retrieving financial data.
*   **Google Calendar API:** Integrated for synchronizing events and meetings.
*   **N8N Webhook:** Optional integration for automation workflows, specifically for attachments.

## Interactive Tour System (Implemented)
*   **Date:** October 15, 2025
*   **Status:** Fully functional across all pages
*   **Components:**
    *   **TourManager** (`src/lib/tourManager.ts`): Centralized state management for all tours using localStorage
    *   **TourStyles** (`src/components/tours/TourStyles.ts`): Premium dark theme with gold accents (#D4AF37), Portuguese locale
    *   **7 Page-Specific Tours:**
        - Dashboard Tour - Main dashboard overview
        - Analysis Tour - Executive analysis and metrics
        - Clients Tour - Client management features
        - Calendar Tour - Google Calendar integration
        - Workspace Tour - Notion-style workspace
        - Billing Tour - Financial management and Open Banking
        - Settings Tour - Configuration and integrations
    *   **UI Components:**
        - TourHelpButton: Floating (?) button for manual tour restart
        - TourProgress: Card showing exploration progress (0-100%)
*   **Features:**
    *   Auto-starts on first page visit (1 second delay)
    *   Progress tracking via localStorage
    *   83 data-tour attributes for precise element targeting
    *   Premium UX with skip options and progress indicators
    *   Encourages feature exploration and testing
*   **Architecture:**
    *   Each tour uses react-joyride with centralized styles
    *   TourManager tracks completion state per page
    *   Non-intrusive design with manual trigger option
    *   Responsive and mobile-friendly

## GitHub Import to Replit (Latest)
*   **Date:** December 15, 2025
*   **Status:** ✅ Successfully imported and running
*   **Import Process:**
    1. Fresh GitHub repository clone to Replit
    2. PostgreSQL database already provisioned (DATABASE_URL exists)
    3. Dependencies installed via `npm install` (614 packages)
    4. Database schema pushed via `npm run db:push` (Drizzle ORM)
    5. Workflow "Dev Server" configured to run `npm run dev` on port 5000
    6. .gitignore updated with Node.js/React/TypeScript standards
    7. Deployment configured for VM: build=`npm run build`, run=`npm start`
*   **Running Configuration:**
    *   Dev Server: Port 5000 (0.0.0.0) - Integrated Express + Vite
    *   Vite HMR: Configured for Replit proxy (WSS on port 443 via REPLIT_DEV_DOMAIN)
    *   Environment: Development mode with mock data (Supabase optional)
    *   Database: PostgreSQL with Drizzle ORM schema synced
*   **Access:**
    *   URL: Frontend & Backend on port 5000 (single integrated server)
    *   Default credentials: admin@empresa.com / 123456
*   **Application Status:**
    *   ✅ Server running successfully
    *   ✅ Database connected and schema migrated
    *   ✅ Frontend loading with Vite HMR
    *   ✅ Mock data mode active (Supabase credentials optional)
    *   ✅ All API endpoints responding (dashboard, automation, billing, etc.)
*   **Notes:**
    *   Application runs in mock data mode until Supabase credentials are configured
    *   All external integrations (Pluggy, Google Calendar, Supabase) can be configured via the Settings UI (/configuracoes)
    *   The server uses Vite middleware in development for HMR support
    *   Interactive tours auto-start on first visit to each page, or can be manually triggered via the (?) button
    *   Deployment ready: Click "Deploy" button in Replit to publish to production

## Replit Environment Setup (Completed)
*   **Date:** October 15, 2025
*   **Status:** Successfully configured and running
*   **Setup Steps Completed:**
    1. Dependencies installed via `npm install`
    2. PostgreSQL database configured (DATABASE_URL available)
    3. Database schema pushed via `npm run db:push`
    4. Workflow "Dev Server" configured to run `npm run dev` on port 5000
    5. Deployment configured for VM with build command `npm run build` and run command `npm start`
    6. .gitignore file created with Node.js/React/TypeScript standards
    7. Interactive tour system implemented across all 7 main pages
*   **Running Configuration:**
    *   Dev Server: Port 5000 (0.0.0.0)
    *   Vite HMR: Configured for Replit proxy (WSS on port 443)
    *   Environment: Development mode with mock data (Supabase optional)
*   **Access:**
    *   Frontend & Backend: Port 5000 (integrated server)
    *   Default credentials: admin@empresa.com / 123456
*   **Notes:**
    *   Application runs in mock data mode until Supabase credentials are configured
    *   All external integrations (Pluggy, Google Calendar, Supabase) can be configured via the Settings UI
    *   The server uses Vite middleware in development for HMR support
    *   Interactive tours auto-start on first visit to each page, or can be manually triggered via the (?) button