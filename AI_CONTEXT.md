# eeMo – AI Project Context

## 1. Project Identity

**Project Name:** eeMo

**Project Type:** Two-person online photo booth web application

**Purpose:**

eeMo allows two people, especially long-distance friends and couples, to connect through a shared virtual photo booth and create photo strips together.

## 2. Problem Being Solved

People who are physically apart often lack simple, interactive ways to create shared memories.

eeMo aims to provide a fun and accessible online photo booth experience where two participants can join the same room, personalise their experience, select a photo frame, and capture photographs together.

## 3. Target Users

- Long-distance friends.
- Couples.
- Two people who want to create shared digital photo memories.

## 4. Core User Journey

1. User opens the home page.
2. User chooses Create Room or Join Room.
3. The room creator receives a shareable room code.
4. The second participant joins using that code.
5. Both participants enter their names.
6. Both participants select different available colours.
7. Both participants click Ready.
8. The application proceeds when both are ready.
9. Both participants select a photo frame.
10. The application proceeds when both select the same frame.
11. The photo booth interface displays the selected frame and participant information.
12. Participants capture photographs and can retake them.
13. A final review popup allows participants to accept or retake their photographs.

## 5. Confirmed Product Rules

- A room supports exactly two participants.
- Participants join through a room code.
- Each participant selects a name and colour.
- The two participants cannot use the same colour.
- Both participants must be ready before proceeding.
- Both participants must agree on the same photo frame.
- The photo booth supports photo capture and retakes.

## 6. Current Technical Context

The existing project contains:

- `index.html`
- `styles.css`
- `app.js`
- `server.py`

The existing server has successfully been started locally.

**Important:** The exact backend framework, communication mechanism, database, and production architecture have not yet been verified. Inspect the source code before making technical assumptions.

## 7. Development Principles

When assisting with this project:

- Keep the implementation beginner-friendly and understandable.
- Prefer simple solutions over unnecessary complexity.
- Do not introduce unnecessary dependencies.
- Keep frontend and backend responsibilities clear.
- Validate user inputs.
- Handle errors gracefully.
- Avoid exposing secrets or credentials.
- Consider the experience of both participants.
- Test shared functionality using two separate browser sessions.
- Keep documentation updated as implementation changes.

## 8. Current Project Status

- Existing application files are available.
- Local server startup has been verified.
- Project documentation is being prepared.
- Full source-code review is pending.
- Technical decisions are not all finalised.
- Deployment is pending.

## 9. Instructions for AI Assistants

Before implementing anything:

1. Read this file and `AGENTS.md`.
2. Review relevant files in the repository.
3. Check the related documentation in the `docs/` directory.
4. Understand the existing implementation before changing it.
5. Ask questions if an important requirement is unclear.
6. Explain the proposed approach before making significant changes.

Do not claim that a feature is implemented unless it has been verified.

Do not replace the existing technology stack without discussing the reasons first.

## 10. Source of Truth

Use the following documents when working on eeMo:

- `README.md` – Project overview and setup information.
- `docs/REQUIREMENTS.md` – Functional and non-functional requirements.
- `docs/ARCHITECTURE.md` – System architecture.
- `docs/TECH_STACK.md` – Technology investigation.
- `docs/BEST_PRACTICES.md` – Development guidelines.
- `docs/DECISIONS.md` – Recorded project decisions.
- `docs/ROADMAP.md` – Planned development phases.
- `docs/PROGRESS.md` – Current development status.