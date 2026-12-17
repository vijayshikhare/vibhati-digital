# Architecture

## Overview

VIBHATI DIGITAL is built as a modern web platform using Next.js, React and TypeScript. The production application is hosted on Vercel and integrates with external services for backend/data functionality and email delivery.

This document intentionally describes the architecture at a high level. It does not expose private routes, database schemas, secrets, internal admin details or production infrastructure configuration.

## High-level component view

```text
                   Website visitors
                          |
                          v
                 Custom domain / DNS
                          |
                          v
                   Vercel deployment
                          |
                          v
                  Next.js application
                          |
              +-----------+-----------+
              |           |           |
              v           v           v
          UI pages    Server-side   Metadata /
          and UI      functionality SEO
          components      |
                          |
                 +--------+--------+
                 |                 |
                 v                 v
             Supabase            Resend
          backend/data         email delivery
             services           integration
```

## Main layers

### Presentation layer

React components and Tailwind CSS provide the website interface and responsive layouts.

### Application layer

Next.js provides the application framework and server-side capabilities used by the production platform. Exact route handlers and business logic remain in the private production repository.

### Backend and data integration

Supabase is used for backend and database-related integration. This showcase does not publish table names, access policies, credentials or private data structures.

### Communication integration

Resend is used for email-related functionality. API keys, sender configuration and private delivery details must remain in environment variables.

### Hosting and delivery

The production website is deployed through Vercel and served using the configured custom domain.

## Security boundaries

Never add the following to this public repository:

- `.env`, `.env.local` or production environment values.
- Supabase service-role keys or other privileged tokens.
- Resend API keys.
- Admin passwords, session secrets or private access URLs.
- Customer records, phone numbers, email addresses or tracking details.
- Database exports, backups or production logs.
- Internal API documentation that would expose privileged operations.

## Architecture maintenance

Update this document only when the production architecture changes. Keep diagrams conceptual and avoid publishing implementation details that could weaken production security.
