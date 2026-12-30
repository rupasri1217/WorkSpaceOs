<div align="center">

# WorkspaceOS
### Engineering Team Workspace Platform

One workspace. Connected teams. Secure collaboration.

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Wasp](https://img.shields.io/badge/Wasp-F5A623?style=for-the-badge)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

</div>

---

## Overview
WorkspaceOS is a multi-tenant SaaS project designed to centralize engineering team management, project coordination, collaboration and repository connectivity within a secure digital workspace.

## Problem Statement
Managing software projects, team members, permissions and repository information across multiple platforms can increase administrative complexity and reduce visibility. WorkspaceOS aims to consolidate these workflows within a single engineering workspace.

## Objectives
- Simplify organization and project administration.
- Enable structured collaboration across engineering teams.
- Establish secure, role-based access to workspace resources.
- Integrate development activity and SaaS administration.

## Product Design
| Module | Purpose |
|---|---|
| 🏢 Workspace Management | Organization creation and workspace switching |
| 📁 Project Management | Organizing and managing engineering projects |
| 👥 Team Collaboration | Invitations, memberships and team administration |
| 🔐 Role-Based Access Control | Owner, Admin and Member permissions |
| 🗂️ Multi-Tenant Architecture | Organization-level data separation |
| 🛡️ Authentication and Security | OAuth, OTP and multi-factor authentication |
| 🔗 Repository Integration | GitHub repository connectivity and activity tracking |
| 💳 Subscription Management | Razorpay billing and payment workflows |
| 📊 Activity Monitoring | Audit logs, activity feeds and notifications |
| ⚙️ API Integration | API keys and webhooks |

## System Design
The proposed architecture uses a React and TypeScript interface, a Wasp and Node.js application layer, Prisma for database access and PostgreSQL for relational data storage. The security design centers on organization-scoped access and role-based authorization, with external integrations for repository management and payments.
## Application Workflow
1. A user signs in and creates or joins an organization.
2. The organization owner invites team members and assigns appropriate roles.
3. Team members create and organize projects within their workspace.
4. Connected GitHub repositories provide development activity and project context.
5. Access checks restrict each operation to authorized members of the corresponding organization.
6. Workspace events feed activity records and administrative oversight.

## Architecture Diagram
```mermaid
flowchart TD
    U[User] --> F[React / TypeScript Interface]
    F --> B[Wasp / Node.js Backend]
    B --> A[Authentication and Authorization]
    A --> T[Tenant-Scoped Operations]
    T --> P[Prisma ORM]
    P --> D[(PostgreSQL)]
    T --> G[GitHub API]
    T --> R[Razorpay API]
    G --> W[Webhook Processing]
    R --> W
    W --> B
```

## Core Data Model
| Entity | Responsibility |
|---|---|
| User | Account identity and authentication |
| Organization | Independent workspace and administrative boundary |
| Membership | User-to-organization association and assigned role |
| Project | Engineering project belonging to a workspace |
| Repository | Connected source-code repository |
| Activity Log | Records of important workspace operations |

## Practical Use Case
A startup with multiple engineering teams creates separate workspaces for its products. Each workspace has its own projects, members and linked repositories. Administrators manage permissions while developers access the resources relevant to their teams. The architecture is intended to prevent unauthorized cross-workspace access.

## Design Principles
- Tenant isolation and least-privilege access
- Modular and maintainable architecture
- Server-side validation of permissions
- Secure handling of tokens and integration credentials
- Responsive, consistent user experience

## Technology Stack
- **Frontend:** React, TypeScript
- **Backend:** Node.js, Wasp
- **Database:** PostgreSQL, Prisma ORM
- **Security design:** OAuth, RBAC, OTP, MFA
- **Integrations:** GitHub API, Razorpay, Webhooks
- **Development tools:** Git, Docker, WSL

## Target Users
Software development teams, startups, engineering managers and student project teams.

---

## Source Attribution & License
Foundation: [Open SaaS](https://github.com/wasp-lang/open-saas), by the Wasp team. Original copyright notices and MIT license are retained. See the [upstream documentation](https://docs.opensaas.sh/) for starter setup.
