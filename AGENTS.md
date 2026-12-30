# AGENTS.md – Development Instructions

## 1. Project Overview

This repository contains eeMo, a two-person online photo booth application.

The application allows two participants to join a shared room, personalise their experience, select a common photo frame, and capture photographs together.

Before making changes, read `AI_CONTEXT.md` and the relevant documentation in `docs/`.

## 2. General Development Rules

- Understand the existing code before modifying it.
- Keep solutions simple and maintainable.
- Avoid unnecessary dependencies.
- Do not rewrite working code without a clear reason.
- Follow the existing project structure and coding style.
- Use meaningful variable and function names.
- Write small, reusable functions.
- Keep frontend and backend responsibilities separate.
- Avoid duplicating logic.
- Add comments when logic is not self-explanatory.

## 3. Requirements and Scope

- Follow the confirmed requirements in `docs/REQUIREMENTS.md`.
- Do not invent new product requirements.
- Do not add features outside the agreed scope without discussing them first.
- Clearly distinguish implemented features from proposed features.
- Ask for clarification when requirements are ambiguous.

## 4. Frontend Guidelines

- Keep the interface simple and intuitive.
- Maintain a consistent visual style.
- Ensure the interface works on different screen sizes.
- Provide useful loading and error states.
- Validate user input before submitting it.
- Avoid unnecessarily complicated UI components.
- Keep participant information visually distinguishable.

## 5. Backend Guidelines

- Validate all incoming requests.
- Never trust client-side validation alone.
- Handle invalid room codes and unavailable rooms.
- Enforce the two-participant room limit on the server.
- Keep room and participant state consistent.
- Return meaningful error responses.
- Avoid exposing internal errors or sensitive information.

## 6. Shared State and Real-Time Behaviour

- Ensure both participants see consistent room information.
- Handle participant readiness correctly.
- Do not proceed until both participants agree on a photo frame.
- Consider disconnects and reconnection scenarios.
- Avoid inconsistent photo counts or session states.

The exact real-time communication implementation must follow the architecture decision made after source-code review.

## 7. Security Guidelines

- Do not commit API keys, passwords, tokens, or other secrets.
- Use environment variables for sensitive configuration.
- Validate and sanitise user-controlled input.
- Do not expose unnecessary personal information.
- Avoid trusting room codes as proof of identity.
- Review file upload and photo storage risks before implementing them.

## 8. Testing Guidelines

Before marking work as complete:

- Test the normal user flow.
- Test invalid inputs.
- Test relevant failure scenarios.
- Test using two separate browser sessions.
- Check that both participants receive consistent updates.
- Verify that existing functionality has not broken.

Do not claim tests passed unless they were actually executed.

## 9. Documentation Guidelines

Whenever implementation or technical decisions change:

- Update the relevant documentation.
- Update `docs/PROGRESS.md`.
- Record significant technical decisions in `docs/DECISIONS.md`.
- Keep `AI_CONTEXT.md` consistent with the actual project.

## 10. Working Process

For every implementation task:

1. Understand the requested change.
2. Inspect the relevant files.
3. Explain the proposed solution.
4. Identify files that need modification.
5. Implement only the requested scope.
6. Run relevant checks and tests.
7. Explain what changed.
8. Mention anything that remains incomplete.

For significant changes, wait for approval before modifying files.

## 11. Important Restrictions

- Do not change the technology stack without approval.
- Do not introduce authentication or payment features unless requested.
- Do not add a database without an agreed requirement and design.
- Do not remove existing functionality without approval.
- Do not commit or push changes unless explicitly requested.
- Do not mark unverified functionality as completed.

## 12. Main Development Goal

Build eeMo as a reliable, understandable, and maintainable two-person photo booth application.

Prioritise a working core experience over unnecessary complexity.
