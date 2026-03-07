Welcome to the SWE-574 wiki!

## Project Plan

### 1. Project Overview

**The Hive Platform** is a community-oriented time-bank service exchange platform where users offer and request services, earn and spend time credits, and interact through forums, chat, and events.

| Item              | Detail                                                              |
|-------------------|---------------------------------------------------------------------|
| Course            | SWE 574 — Software Development as a Team                           |
| University        | Boğaziçi University                                                |
| Semester          | Spring 2026                                                        |
| Live Application  | https://swe.gnahh5.easypanel.host/                                 |
| Repository        | https://github.com/senaoz/SWE-574                                 |
| Backend API Docs  | https://backend-swe.gnahh5.easypanel.host/docs                    |

### 2. Team Members

| #  | Name                  | Github                         |
|----|-----------------------|--------------------------------|
| 1  | Sena Öz               |                                |
| 2  | Yusuf Savaş           |                                |
| 3  | Ayşe Nur Ünal         |                                |
| 4  | Kenan Onur Altunbaş   |                                |

### 3. Tech Stack

| Layer          | Technology                                         |
|----------------|----------------------------------------------------|
| Frontend       | React 18, TypeScript, Vite, Tailwind CSS, Radix UI |
| Backend        | Python 3.11, FastAPI, Pydantic v2                  |
| Database       | MongoDB 7 (Motor async driver)                     |
| Auth           | JWT (python-jose), bcrypt                          |
| Maps           | Leaflet, react-leaflet                             |
| State Mgmt     | Zustand, TanStack React Query                      |
| Infrastructure | Docker, Nginx, GitHub Actions, Easypanel           |
| External APIs  | Wikidata (tag search)                              |

### 4. Milestones & Timeline

#### Milestone 1 — 9 March 2026

| Phase | Period | Activities |
|-------|--------|------------|
| **Planning & Requirements** | Week 1–2 (Feb 3 – Feb 16) | Elicitation questions, requirements gathering, use case analysis, team role assignment |
| **Design & Architecture** | Week 3–4 (Feb 17 – Mar 2) | UML diagrams (use case, class, component, sequence, activity, deployment, state), database schema design, API contract definition |
| **Core Implementation** | Week 3–5 (Feb 17 – Mar 9) | Project scaffolding, Docker setup, CI/CD pipeline, authentication (register/login), user profiles, service CRUD, TimeBank core |
| **M1 Deliverables** | Mar 9 | Software design document, deployed application, initial feature set, M1 report |

#### Milestone 2 — 13 April 2026

| Phase | Period | Activities |
|-------|--------|------------|
| **Feature Expansion** | Week 6–8 (Mar 10 – Mar 30) | Handshake/join-request flow, transaction confirmation, ratings & reviews, chat system, forum (discussions & events), badge system |
| **Integration & Polish** | Week 9–10 (Mar 31 – Apr 13) | Map integration (services + events), image uploads, admin panel, Wikidata tag search, UI/UX refinements, responsive design |
| **Testing & QA** | Week 9–10 (Mar 31 – Apr 13) | Unit tests (pytest), integration tests, cross-browser testing, bug fixes |
| **M2 Deliverables** | Apr 13 | Updated software design, fully deployed application, test reports, M2 report |

#### Post-Milestone 2 (Stretch Goals)

| Item | Description |
|------|-------------|
| Mobile (PWA) | Progressive Web App or React Native wrapper |
| Push Notifications | Forum, events, matches, TimeBank, handshake, chat notifications |
| Recommendations | Tag-based, trending, location-aware, history-driven recommendations |
| Onboarding | Guided new-user interest selection, popular/trending content |

### 5. Work Breakdown Structure (WBS)

```
The Hive Platform
├── 1. Project Management
│   ├── 1.1 Requirements elicitation
│   ├── 1.2 Sprint planning & retrospectives
│   ├── 1.3 Milestone reports
│   └── 1.4 Risk management
│
├── 2. Design & Architecture
│   ├── 2.1 UML diagrams
│   ├── 2.2 Database schema
│   ├── 2.3 API contract (OpenAPI)
│   └── 2.4 UI/UX wireframes
│
├── 3. Backend Development
│   ├── 3.1 Auth module (register, login, JWT)
│   ├── 3.2 User management (profiles, roles, badges)
│   ├── 3.3 Service module (CRUD, matching, lifecycle)
│   ├── 3.4 Handshake / join-request flow
│   ├── 3.5 TimeBank & transactions
│   ├── 3.6 Chat system
│   ├── 3.7 Forum (discussions, events, comments)
│   ├── 3.8 Ratings & reviews
│   ├── 3.9 Admin & analytics
│   ├── 3.10 File uploads
│   └── 3.11 Wikidata integration
│
├── 4. Frontend Development
│   ├── 4.1 Auth pages (register, login)
│   ├── 4.2 Dashboard & map view
│   ├── 4.3 Service detail & comments
│   ├── 4.4 User profiles & settings
│   ├── 4.5 Forum pages (discussions, events)
│   ├── 4.6 Chat UI
│   ├── 4.7 Admin panel
│   └── 4.8 Responsive design & accessibility
│
├── 5. Infrastructure & DevOps
│   ├── 5.1 Docker containerization
│   ├── 5.2 CI/CD pipeline (GitHub Actions → Easypanel)
│   ├── 5.3 Nginx reverse proxy
│   └── 5.4 Database migrations
│
├── 6. Testing & QA
│   ├── 6.1 Unit tests (backend)
│   ├── 6.2 Integration tests
│   ├── 6.3 Frontend testing
│   └── 6.4 Manual QA & bug triage
│
└── 7. Documentation
    ├── 7.1 README & setup guides
    ├── 7.2 API documentation
    ├── 7.3 Software design report
    └── 7.4 Meeting notes & wiki
```

### 6. Risks & Mitigations

| # | Risk | Likelihood | Impact | Mitigation |
|---|------|------------|--------|------------|
| R1 | Scope creep beyond milestone deadlines | High | High | Strict backlog prioritization; defer stretch goals |
| R2 | Integration issues between frontend/backend | Medium | High | API contract first; parallel development with mocks |
| R3 | Team member unavailability | Medium | Medium | Cross-training; shared code ownership; documentation |
| R4 | Database performance with growing data | Low | Medium | Indexing strategy; pagination; load testing |
| R5 | Third-party API downtime (Wikidata) | Low | Low | Graceful degradation; cached fallbacks |
| R6 | Deployment/infrastructure failures | Low | High | Docker reproducibility; rollback strategy; health checks |

### 7. Definition of Done

A feature is considered **done** when:

- [ ] Code is implemented and follows project conventions
- [ ] Unit/integration tests pass
- [ ] Code is reviewed by at least one other team member
- [ ] Feature is deployed to the live environment
- [ ] API documentation is updated (if applicable)
- [ ] No critical or high-severity bugs remain

### 8. Tools & Platforms

| Purpose | Tool |
|---------|------|
| Version Control | Git / GitHub |
| Project Tracking | GitHub Issues & Projects |
| CI/CD | GitHub Actions |
| Hosting | Easypanel |
| Documentation | GitHub Wiki, Markdown reports |
| Communication | See Communication Plan |
| Design | Mermaid (UML), Figma (optional) |
