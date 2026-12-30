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
