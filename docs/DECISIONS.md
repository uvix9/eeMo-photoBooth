# Project Decisions and Architecture Decision Records

## 1. Introduction

This document records important product, architectural, and technical decisions made during the development of eeMo.

The purpose is to maintain a history of decisions, explain why particular approaches were selected, and document their consequences.

## 2. Decision Status

Decisions are classified as:

- **Proposed:** An idea under consideration.
- **Accepted:** A confirmed decision.
- **Rejected:** An approach that was considered but not selected.
- **Superseded:** A previous decision replaced by a newer one.

## 3. Decision Log

| ID      | Decision                                       | Status       |
| ------- | ---------------------------------------------- | ------------ |
| ADR-001 | Application name: eeMo                         | Accepted     |
| ADR-002 | Application supports two participants per room | Accepted     |
| ADR-003 | Shared room creation and joining workflow      | Accepted     |
| ADR-004 | Individual participant colour selection        | Accepted     |
| ADR-005 | Both participants must agree on a photo frame  | Accepted     |
| ADR-006 | Shared photo booth session                     | Accepted     |
| ADR-007 | Frontend technology selection                  | Under Review |
| ADR-008 | Backend technology selection                   | Under Review |
| ADR-009 | Real-time communication approach               | Under Review |
| ADR-010 | Database selection                             | Under Review |
| ADR-011 | Deployment platform                            | Pending      |

## 4. Architecture Decision Records

### ADR-001: Application Name

**Status:** Accepted

**Context:**

A name was required to identify the online photo booth application.

**Decision:**

The application is named eeMo.

**Reasoning:**

The name is short and represents the application's shared experience between two people.

**Consequences:**

The name eeMo will be used throughout the source code, documentation, and project presentation.

---

### ADR-002: Two-Person Room Design

**Status:** Accepted

**Context:**

The application is intended for long-distance friends and couples who want to use a virtual photo booth together.

**Alternatives Considered:**

1. Single-user photo booth.
2. Two-person shared photo booth.
3. Group photo booth supporting multiple participants.

**Decision:**

Each room is designed for two participants.

**Reasoning:**

A two-person experience keeps the initial application focused and simplifies the shared photo booth workflow.

**Consequences:**

Room management must prevent more than two participants from joining the same room.

---

### ADR-003: Room Creation and Joining

**Status:** Accepted

**Context:**

Participants need a way to connect to the same photo booth session remotely.

**Alternatives Considered:**

1. Account-based invitations.
2. Shareable room codes.
3. Public room discovery.

**Decision:**

Use a room creation and joining workflow based on unique room codes.

**Reasoning:**

Room codes provide a simple way to invite another participant without requiring a complete account management system.

**Consequences:**

The application must generate, validate, and manage room codes.

---

### ADR-004: Individual Colour Selection

**Status:** Accepted

**Context:**

Participants should be able to personalise their photo booth experience.

**Decision:**

Each participant selects a colour, and the same colour cannot be assigned to both participants.

**Reasoning:**

This provides a simple way to visually distinguish participants.

**Consequences:**

The system must track colour assignments and prevent duplicate selections.

---

### ADR-005: Shared Photo Frame Agreement

**Status:** Accepted

**Context:**

The photo booth experience should be shared rather than allowing each participant to proceed independently.

**Alternatives Considered:**

1. Allow each participant to select a different frame.
2. Let one participant decide the frame.
3. Require both participants to agree.

**Decision:**

Both participants must select the same frame before proceeding.

**Reasoning:**

This ensures both participants share the same photo booth layout.

**Consequences:**

The application must compare participant selections and control progression based on agreement.

---

### ADR-006: Shared Photo Booth Session

**Status:** Accepted

**Context:**

Both participants need to capture photographs as part of a shared experience.

**Decision:**

Provide a photo booth interface displaying the selected frame, participant names, photo counts, capture controls, and retake options.

**Reasoning:**

These features form the core photography experience of eeMo.

**Consequences:**

The application must manage photo slots and capture progress.

---

### ADR-007: Frontend Technology

**Status:** Under Review

**Context:**

The application requires an interactive browser-based interface.

**Alternatives:**

- HTML, CSS and JavaScript.
- React.
- Vue.js.

**Current Observation:**

The existing project contains HTML, CSS and JavaScript files.

**Final Decision:**

Pending source-code review.

---

### ADR-008: Backend Technology

**Status:** Under Review

**Context:**

The application requires server-side room management and participant coordination.

**Alternatives:**

- Python.
- Node.js with Express.
- Python with Flask or FastAPI.

**Current Observation:**

The existing project contains a Python server file.

**Final Decision:**

Pending source-code review.

---

### ADR-009: Real-Time Communication

**Status:** Proposed

**Context:**

Both participants need to receive updates about shared room activities.

**Alternatives:**

- WebSockets.
- Socket.IO.
- HTTP polling.

**Final Decision:**

Pending investigation of the existing implementation.

---

### ADR-010: Database Selection

**Status:** Proposed

**Context:**

The application may require persistent storage for room and photograph information.

**Alternatives:**

- SQLite.
- PostgreSQL.
- MongoDB.

**Final Decision:**

Pending requirements and architecture review.

---

### ADR-011: Deployment Platform

**Status:** Proposed

**Context:**

The application currently runs locally and requires a future deployment strategy.

**Decision:**

No deployment platform has been selected.

**Reasoning:**

Deployment requirements and hosting costs need to be evaluated first.

## 5. Updating Decisions

Whenever an important decision changes:

1. Record the previous decision.
2. Explain why it needs to change.
3. Evaluate alternatives.
4. Document the new decision.
5. Update related architecture and technology documents.

## 6. Document Status

**Status:** Initial Decision Register

Product-level decisions are recorded based on the confirmed project description. Technical decisions remain under investigation until verified.
