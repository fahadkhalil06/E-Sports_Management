<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=700&size=30&pause=1100&color=38BDF8&center=true&vCenter=true&width=850&lines=E-Sport+Tournament+Management+System;Plan.+Organize.+Compete.+Track+Progress." alt="E-Sport Tournament Management System animated title" />

### A Software Requirements Engineering & Agile Scrum Project

<p>
  <img src="https://img.shields.io/badge/Project-SRE%20Lab-0F766E?style=for-the-badge" alt="SRE Lab" />
  <img src="https://img.shields.io/badge/Methodology-Scrum-2563EB?style=for-the-badge" alt="Scrum" />
  <img src="https://img.shields.io/badge/Project%20Management-Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white" alt="Jira" />
  <img src="https://img.shields.io/badge/Documentation-Requirements-7C3AED?style=for-the-badge" alt="Requirements" />
</p>

**A structured plan for managing esports tournaments — from player registration and bracket generation to match results, rankings, and dispute handling.**

[Overview](#-project-overview) · [Requirements](#-requirements) · [Workflow](#-system-workflow) · [Scrum & Jira](#-scrum--jira-workflow) · [My Contribution](#-my-contribution)

</div>

---

## 📌 Project Overview

The **E-Sport Tournament Management System (ETMS)** is a proposed web-based platform intended to bring players, tournament organizers, administrators, and spectators together in one place.

The project was completed as part of the **Software Requirements Engineering (SRE) Lab**. Its focus was on understanding the problem domain, identifying stakeholders, documenting functional and non-functional requirements, writing user stories, and organizing the project using the **Scrum framework in Jira**.

> **Project scope:** The supplied materials document the requirements and Agile project-management workflow. They do not include the source code or a deployed implementation of the proposed web application.

### At a glance

| Item | Details |
|---|---|
| Project | E-Sport Tournament Management System (ETMS) |
| Course | Software Requirements Engineering (SRE) Lab |
| Institution | SZABIST |
| Project type | Requirements engineering and Agile project planning |
| Methodology | Scrum |
| Project management tool | Jira |
| Team size | 4 members |
| Planned timeline | 3 sprints across 6 weeks |

## 🎯 Problem & Project Goals

Organizing an esports tournament involves several connected activities: registering players, defining tournament rules, generating brackets, scheduling matches, publishing results, and keeping rankings updated. ETMS was planned to bring these activities into one organized platform.

The main goals were to:

- Define clear requirements for players, organizers, administrators, and spectators.
- Support tournament creation and multiple competition formats.
- Plan match brackets, schedules, announcements, and leaderboard updates.
- Provide a process for reporting and resolving match disputes.
- Give administrators tools for account management and reporting.
- Organize the project into prioritized work using a Scrum product backlog and sprint backlogs.

## 👥 Stakeholders

| Stakeholder | Role in the system | Main expectations |
|---|---|---|
| Players / Gamers | External user | Register, join tournaments, view schedules, and follow rankings |
| Tournament Organizers | Internal user | Create tournaments, configure rules, manage brackets, and publish results |
| Administrators | Internal user | Manage accounts, monitor the platform, resolve disputes, and generate reports |
| Spectators | External user | Follow matches, view scores, and access live-stream links |
| Development Team | Internal stakeholder | Work from clear requirements and deliver planned sprint tasks |

## ✨ Planned System Capabilities

| Module | Planned capabilities | Main users |
|---|---|---|
| User accounts | Registration, login, profile management, password reset, and role-based access | All registered roles |
| Tournament management | Create tournaments, set game title, format, rules, team size, eligibility, and registration deadline | Organizers |
| Player registration | Browse available tournaments and register individually or as a team | Players |
| Bracket & match management | Generate brackets, schedule matches, update results, and advance participants | Organizers |
| Leaderboard & rankings | Show tournament rankings and update standings when results are entered | Players, spectators |
| Dispute management | Submit a result dispute and allow administrators to review and resolve it | Players, administrators |
| Reporting & analytics | View platform statistics and export tournament reports in PDF or CSV formats | Administrators |
| Live-stream access | Provide links for spectators to follow matches | Spectators |
| Notifications | Notify participants about schedules, changes, and announcements | Players, organizers |

## 🧩 Requirements

Requirements were grouped into **Functional Requirements (FRs)**, which describe what the system should do, and **Non-Functional Requirements (NFRs)**, which describe quality expectations and constraints.

### Functional requirements

| ID / Area | Requirement summary |
|---|---|
| FR-01 | Allow users to register and create accounts. |
| FR-02 | Provide login and authentication functionality. |
| FR-03 | Enforce role-based access for players, organizers, administrators, and spectators. |
| FR-04 | Allow users to create, edit, and manage profiles. |
| FR-05 | Allow organizers to create and configure tournaments. |
| FR-06 | Support single-elimination, double-elimination, and round-robin formats. |
| FR-07 | Generate tournament brackets automatically after registration closes. |
| FR-08 | Allow players to register and participate in tournaments. |
| FR-09 | Schedule matches and display match timings. |
| FR-10 | Send notifications for match schedules, updates, and announcements. |
| Additional scope | Support result publishing, leaderboard updates, dispute resolution, administrative reporting, password reset, and live-stream links. |

### Non-functional requirements

The final SRE project report specifies the following targets:

| ID | Category | Requirement | Priority |
|---|---|---|---|
| NFR-1 | Performance | Support at least 500 concurrent users without performance degradation. | High |
| NFR-2 | Security | Encrypt user passwords before storage; do not retain plain-text credentials. | High |
| NFR-3 | Availability | Target at least 99.5% uptime, excluding planned maintenance. | High |
| NFR-4 | Scalability | Allow server capacity to scale during peak registration and live-event periods. | High |
| NFR-5 | Usability | Provide a responsive interface across desktop, tablet, and mobile browsers. | High |
| NFR-6 | Maintainability | Follow clean, modular design practices to support future updates. | High |

> **Documentation note:** The accompanying requirements worksheet contains different draft targets for availability (99.9%) and concurrent users (1,000). The table above follows the values in the final project report (99.5% and 500 users). These values should be reconciled before using them as a formal specification.

## 🔄 System Workflow

The following diagram summarizes the **planned user and tournament workflow** described in the requirements. It represents the intended system behavior, not a claim that a working application was implemented.

```mermaid
flowchart TD
    A([Start]) --> B[User opens ETMS]
    B --> C{Select user role}
    C -->|Player| D[Register or log in]
    C -->|Organizer| E[Organizer logs in]
    C -->|Administrator| F[Administrator logs in]
    C -->|Spectator| G[Browse tournament information]

    E --> H[Create tournament and configure rules]
    H --> I[Players browse and register]
    D --> I
    I --> J{Registration deadline reached?}
    J -->|No| I
    J -->|Yes| K[Generate tournament bracket]
    K --> L[Schedule matches and notify participants]
    L --> M[Play matches]
    M --> N[Organizer publishes result]
    N --> O[Update leaderboard and rankings]
    O --> P{Dispute submitted?}
    P -->|Yes| Q[Administrator reviews dispute]
    Q --> R[Resolve dispute and record decision]
    P -->|No| S[Continue tournament]
    R --> S
    S --> T{Tournament finished?}
    T -->|No| L
    T -->|Yes| U[Finalize results and generate reports]
    G --> V[Follow live stream, brackets, and scores]
    F --> W[Manage users and platform reports]
    U --> X([End])
```

### User journey by role

| Role | Typical journey |
|---|---|
| Player | Register / log in → Browse tournaments → Join tournament → View schedule → Follow results and ranking → Submit dispute if needed |
| Organizer | Log in → Create tournament → Configure rules → Manage registrations → Generate brackets → Schedule matches → Publish results |
| Administrator | Log in → Manage accounts → Review disputes → Monitor platform → Generate reports |
| Spectator | Browse tournament → View brackets and scores → Open live-stream link |

## 🏃 Scrum & Jira Workflow

The team used **Scrum** to organize the work into a prioritized product backlog and three two-week sprints. Jira was used to track stories, assignments, priorities, sprint work, and board status.

### Requirements-to-delivery workflow

```mermaid
flowchart LR
    A[Identify stakeholders] --> B[Gather requirements]
    B --> C[Write user stories]
    C --> D[Prioritize product backlog]
    D --> E[Sprint planning]
    E --> F[To Do]
    F --> G[In Progress]
    G --> H[In Review]
    H --> I[Done]
    I --> J[Sprint review]
    J --> K[Retrospective]
    K -->|Next sprint| D
```

### Jira board states

| Status | Meaning |
|---|---|
| To Do | Work is planned but has not started. |
| In Progress | A team member is actively working on the task. |
| In Review | Work is ready for review or verification. |
| Done | The task is considered complete. |

### Sprint timeline

| Sprint | Timeline | Planned focus |
|---|---|---|
| Sprint 1 | Weeks 1–2 | User authentication, database design, tournament creation, repository and CI setup |
| Sprint 2 | Weeks 3–4 | Bracket generation, match scheduling, leaderboard, player registration |
| Sprint 3 | Weeks 5–6 | Result announcements, dispute management, analytics, reports, live-stream integration, final testing |

### Planned sprint task allocation

| Sprint | Task | Assigned member | Story points |
|---|---|---:|---:|
| 1 | Design database schema and ERD | Member 1 | 3 |
| 1 | Implement user authentication | Member 2 | 5 |
| 1 | Build tournament creation form | Member 3 | 5 |
| 1 | Set up project repository and CI pipeline | Member 4 | 2 |
| 2 | Bracket generation algorithm | Member 1 | 8 |
| 2 | Match scheduling and calendar view | Member 2 | 5 |
| 2 | Real-time leaderboard update | Member 3 | 5 |
| 2 | Player registration for tournaments | Member 4 | 3 |
| 3 | Live result announcements | Member 1 | 5 |
| 3 | Dispute management module | Member 2 | 5 |
| 3 | Analytics and report export | Member 3 | 8 |
| 3 | Live-stream link integration | Member 4 | 3 |

### Product backlog overview

The project report defines 12 prioritized backlog items under the ETMS Core Platform epic.

| Backlog ID | Item | Priority | Story points |
|---|---|---:|---:|
| PB-01 | User registration and authentication | High | 8 |
| PB-02 | Tournament creation module | High | 13 |
| PB-03 | Player registration for tournament | High | 8 |
| PB-04 | Bracket generation engine | High | 13 |
| PB-05 | Match scheduling system | High | 8 |
| PB-06 | Real-time leaderboard | Medium | 8 |
| PB-07 | Live result announcement | High | 5 |
| PB-08 | Admin user management | High | 5 |
| PB-09 | Dispute management system | Low | 5 |
| PB-10 | Report generation and analytics | Medium | 8 |
| PB-11 | Live-stream integration | Medium | 5 |
| PB-12 | Notification system | Medium | 5 |

## 🧰 Tools & Concepts

| Area | Tools / concepts |
|---|---|
| Requirements engineering | Stakeholder identification, FRs, NFRs, user stories, scope definition |
| Agile project management | Scrum, product backlog, sprint backlog, sprint planning, reviews, retrospectives |
| Work tracking | Jira Scrum board, issue priorities, assignees, story points, sprint tracking, burndown chart |
| Documentation | Project report, requirements worksheet, diagrams |

## 🙋 My Contribution

The project report identifies **Fahad Khalil (Member 2)** with the following team responsibilities:

- Identifying stakeholder roles and documenting stakeholder expectations.
- Writing the Non-Functional Requirements (NFRs) section.
- Setting up the Jira project workspace.
- Creating the project Epic and assigning stories to sprints.
- Contributing to the project report.

The separate sprint-task allocation table also assigns Member 2 planned work for user authentication (Sprint 1), match scheduling and calendar view (Sprint 2), and dispute management (Sprint 3). These are recorded as planned sprint assignments in the report; the supplied files do not demonstrate that the corresponding application modules were implemented.

## 📚 What I Learned

Through this project, I gained practical experience in:

- Identifying stakeholders and understanding their needs.
- Distinguishing functional requirements from non-functional requirements.
- Writing user stories from different user perspectives.
- Prioritizing requirements and organizing a product backlog.
- Planning work across multiple Scrum sprints.
- Using Jira to manage tasks, assignees, priorities, and workflow states.
- Understanding how requirements engineering supports software planning before development begins.

## 📁 Project Deliverables

The supplied project material includes:

- **Project report (PDF):** System overview, scope, stakeholders, requirements, user stories, backlogs, Scrum plan, team responsibilities, and Jira workflow screenshots.
- **Requirements worksheet (DOCX):** Functional requirements, non-functional requirements, and user stories.

> **File check before publishing:** The ZIP also contains a Draw.io file named `Pizza_Delivery_System.drawio`. Its entities are Customer, Pizza, Order, Delivery, Payment, and Employee, so it appears to belong to a different Pizza Delivery project. It is not used in this ETMS README. Keep it out of this repository unless you replace it with the correct ETMS diagram.

## 🚀 Future Improvements

Possible next steps for turning the requirements plan into a working product:

- Create a responsive web interface for each user role.
- Implement secure registration, authentication, and role-based authorization.
- Build tournament creation, registration, and bracket-generation services.
- Add match scheduling, notifications, and leaderboard updates.
- Implement dispute submission and administrator review workflows.
- Add report exports and live-stream link management.
- Validate the documented performance, availability, security, and scalability targets through testing.

## 👨‍👩‍👧‍👦 Team Project

Developed as a four-member team project for the **Software Requirements Engineering Lab** at **SZABIST**.

---

<div align="center">

**E-Sport Tournament Management System (ETMS)**  
*Turning tournament requirements into an organized Agile delivery plan.*

</div>
