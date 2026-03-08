### 1. Objectives

- Ensure all team members stay aligned on project goals, progress, and blockers
- Maintain transparent decision-making and knowledge sharing
- Facilitate timely resolution of issues and conflicts
- Keep stakeholders (instructor, TAs) informed through milestone deliverables

### 2. Communication Channels

| Channel | Purpose | Audience | Frequency |
|---------|---------|----------|-----------|
| **GitHub Issues** | Feature tracking, bug reports, task assignment | All team members | Continuous |
| **GitHub Pull Requests** | Code reviews, technical discussions | All team members | Per feature/fix |
| **GitHub Wiki** | Meeting notes, elicitation questions, knowledge base | All team members + stakeholders | Updated after each meeting |
| **[GitHub Projects](https://github.com/users/senaoz/projects/2)** | Sprint board, task status tracking | All team members | Updated daily |
| **Team Chat (WhatsApp)** | Quick questions, coordination, informal updates | All team members | As needed (daily) |
| **Video Calls (Google Meet)** | Weekly syncs, sprint planning, retrospectives | All team members | Weekly |
| **Email** | Formal communication with instructor/TAs | Communication lead → stakeholders | As needed |

### 3. Meeting Schedule

#### 3.1 Weekly Team Sync

| Item | Detail |
|------|--------|
| Frequency | Weekly |
| Duration | 60-75 minutes |
| Participants | All 4 team members |
| Format | Video call |
| Agenda | Progress updates, blockers, upcoming tasks, decisions |
| Notes | Published to GitHub Wiki within 24 hours |

**Standing Agenda:**

1. **Check-in** (5 min) — Each member's status (what I did, what I'll do, any blockers)
2. **Demo** (10 min) — Show completed features (if any)
3. **Discussion** (30 min) — Design decisions, technical issues, requirement clarifications
4. **Planning** (25 min) — Assign tasks for the coming week, update GitHub Issues
5. **Action items** (5 min) — Summarize decisions and next steps

#### 3.2 Ad-Hoc Technical Sessions

| Item | Detail |
|------|--------|
| Frequency | As needed |
| Duration | 30 minutes max |
| Participants | Relevant members (min. 2) |
| Format | Video call or pair programming |
| Purpose | Unblock a specific issue, design review, debugging |

#### 3.3 Sprint Planning & Retrospective

| Item | Detail |
|------|--------|
| Frequency | Bi-weekly (aligned with sprints) |
| Duration | 60–90 minutes |
| Participants | All 4 team members |
| Format | Video call |
| Purpose | Review sprint goals, velocity, lessons learned; plan next sprint |

#### 3.4 Milestone Review

| Item | Detail |
|------|--------|
| Frequency | Per milestone (Mar 9, Apr 13) |
| Duration | 90 minutes |
| Participants | All team members |
| Format | Video call + shared screen |
| Purpose | Final review before submission, report preparation, deployment verification |

### 4. Communication Protocols

#### 4.1 Response Time Expectations

| Channel | Expected Response Time |
|---------|----------------------|
| Team Chat | Within 4 hours during working days |
| GitHub Issues/PRs | Within 24 hours |
| Email | Within 48 hours |
| Urgent (tagged @urgent) | Within 2 hours |

#### 4.2 Code Review Protocol

1. Every PR must be reviewed by **at least 1** other team member before merging
2. Reviewer should respond within **24 hours** of assignment
3. Use GitHub review features: Approve, Request Changes, or Comment
4. Prefix PR titles with category: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`

#### 4.3 Decision-Making

| Decision Type | Process |
|---------------|---------|
| Minor (naming, small refactors) | Individual; inform team via commit message |
| Medium (API design, new dependency) | Discuss on GitHub Issue or PR; 1 approval needed |
| Major (architecture, scope change) | Team meeting discussion; majority consensus required |
| Conflict resolution | Escalate to team members; if unresolved, consult instructor |

#### 4.4 Blocker Escalation

1. Attempt to resolve independently (documentation, Stack Overflow)
2. Post in team chat with context and what you've tried
3. If unresolved within 24 hours, create a GitHub Issue labeled `blocker`
4. Discuss at next sync meeting; if urgent, schedule ad-hoc session

### 5. Documentation Standards

| Document | Location | Owner | Update Frequency |
|----------|----------|-------|-----------------|
| Meeting Notes | GitHub Wiki | Kenan | After each meeting |
| Requirements & Elicitation | GitHub Wiki | All members |  As needed |
| Software Design (UML) | `reports/m1_group3.md` | All members | Per milestone |
| API Documentation | Auto-generated (FastAPI `/docs`) | All members | Continuous |
| README & Setup Guides | `README.md`, `backend/README.md`, `frontend/README.md` | Respective owners | As needed |
| Project Plan & Reports | `reports/` | All members | Per milestone |

### 6. Status Reporting

#### Weekly Status Update (async via GitHub)

Each team member updates their assigned GitHub Issues by end of week:
- Move completed items to "Done"
- Add comments on in-progress items with current status
- Flag any items at risk of delay

#### Milestone Report

Compiled collaboratively before each deadline:
- Feature completion status
- Demo of working application
- Known issues and technical debt
- Lessons learned and process improvements

### 7. Conflict Resolution

| Step | Action |
|------|--------|
| 1 | Direct conversation between involved parties |
| 2 | Mediation by a neutral team member |
| 3 | Team meeting discussion with all members |
| 4 | Escalation to course instructor (last resort) |

---