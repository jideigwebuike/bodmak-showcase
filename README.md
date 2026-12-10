# Bodmak — Peer-to-Peer Transaction Platform

## Project Overview

Bodmak is a full-stack peer-to-peer transaction platform inspired
by my five years of independent P2P merchant experience.

Having operated within digital financial marketplaces between
March 2021 and April 2026, I gained firsthand knowledge of
transaction workflows, payment settlements, communication
challenges and marketplace operations.

I began developing Bodmak in September 2025 to translate that
commercial experience into a functional software product.

## Project Information

| Property | Details |
| --- | --- |
| Project type | Independent founder project |
| Industry | Financial technology |
| Development started | September 2025 |
| Development role | Full-Stack Developer |
| Status | MVP developed; demonstration temporarily offline |
| Source code | Private commercial repository |

## Core Features

### Authentication and Account Management

- Credentials-based authentication
- Google OAuth integration
- Email verification
- Two-factor authentication
- Account recovery mechanisms
- Role-based access controls
- Account status management

### Peer-to-Peer Marketplace

- Marketplace order management
- Peer-to-peer transaction workflows
- Transaction status management
- Transaction participant authorization
- Transaction ratings
- Administrative and support workflows

### Real-Time Communication

- Transaction-specific messaging
- User notifications
- Transaction status updates
- Supabase Realtime integration
- JWT-based real-time authentication

### Administrative Functionality

- User account management
- Transaction oversight
- Customer support workflows
- Role-restricted administrative access

### Background Operations

- Scheduled currency rate updates
- Automated order cleanup
- Scheduled data archival
- Vercel Cron Jobs integration

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, Next.js, TypeScript, Tailwind CSS |
| Backend | Node.js, Next.js Server Actions, REST APIs |
| Database | PostgreSQL, Prisma ORM |
| Real-time infrastructure | Supabase Realtime |
| Authentication | Auth.js, JWT, OAuth |
| Media management | ImageKit |
| Hosting | Vercel |
| Monitoring | Sentry |
| Version control | Git, GitHub |

## Application Architecture

```mermaid
flowchart TD
    A[Web Application] --> B[Next.js Application Server]
    B --> C[Authentication and Authorization]
    B --> D[Marketplace and Transaction Services]
    B --> E[File Management]
    C --> F[Prisma ORM]
    D --> F
    F --> G[(PostgreSQL)]
    G --> H[Supabase Realtime]
    H --> A
    E --> I[ImageKit]
    J[Scheduled Background Jobs] --> B
```

This diagram represents a simplified logical view of the
application architecture.

## Selected Engineering Challenges

### Real-Time Communication

Worked on migrating real-time application functionality from
Socket.io to Supabase Realtime to improve compatibility with
the application's hosting architecture.

This involved JWT integration, subscription management,
authorization and production debugging.

### Transaction Authorization

Worked on restricting transaction-specific operations to
authorized participants and designated administrative roles.

This included server-side authorization checks and
transaction-related access controls.

### Authentication and Application Security

Implemented authentication and account management workflows
and undertook systematic security reviews of server-side
operations, session handling and database access.

### Production Infrastructure

Worked with production deployments, environment configuration,
scheduled background operations, dependency management and
runtime troubleshooting.

## Development Approach

- Server-side authorization
- Input validation
- Relational database integrity
- Separation of application responsibilities
- Incremental security improvements
- Version-controlled development
- Production troubleshooting

## Relevant Freelance Services

The practical experience gained through this project is
relevant to assignments involving:

- Next.js and React development
- Authentication and user management
- Marketplace application development
- PostgreSQL and Prisma integration
- Supabase Realtime integration
- Messaging and notification systems
- Administrative dashboards
- Deployment troubleshooting
- Fintech MVP development

## Application Demonstration

Public demonstration access is temporarily unavailable while
the application undergoes maintenance and preparation for
its next development phase.

Screenshots and demonstration materials will be added to
this repository.

## Intellectual Property

This repository contains public-facing project documentation.

The commercial application's source code, internal
infrastructure configuration and proprietary business logic
are maintained in a separate private repository.

## Developer

**Chibuike Jideofor Igwebuike**

Independent Full-Stack Developer

- [GitHub](https://github.com/jideigwebuike)
- [LinkedIn](https://www.linkedin.com/in/chibuike-igwebuike-bb002b237)
- [Email](mailto:jideigwebuike@gmail.com)

Available for junior software engineering opportunities,
freelance development and contract assignments.

