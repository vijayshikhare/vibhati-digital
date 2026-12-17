# Technology Stack

This document summarizes the technologies associated with the VIBHATI DIGITAL production platform. It is a high-level overview, not a complete dependency manifest.

## Core application

| Technology | Role |
|---|---|
| Next.js | Full-stack React application framework |
| React | Component-based user interface |
| TypeScript | Static typing and maintainability |
| Tailwind CSS | Utility-first styling and responsive layouts |

## Integrations and infrastructure

| Technology | Role |
|---|---|
| Supabase | Backend and database integration |
| Resend | Email delivery integration |
| Vercel | Application hosting and deployment |
| Git | Version control |
| GitHub | Repository hosting and project documentation |

## Why this stack

The stack supports a component-based interface, typed application development, server-side functionality and managed integrations. It also provides a deployment workflow suited to a modern web application.

## Version accuracy

The production project has used Next.js 16.4.3 and React 19.2. Verify the current `package.json` and lockfile before publishing exact version badges or describing the complete dependency set. Do not treat this document as a substitute for the actual package manifest.

## Configuration principles

- Keep secrets in environment variables.
- Use separate development and production configuration.
- Never commit environment files or credentials.
- Restrict privileged backend keys to server-side code.
- Review third-party integrations before changing production settings.
