# Software Requirements Specification (SRS)

## 1. Project Information

| Field              | Details                            |
| ------------------ | ---------------------------------- |
| Project Name       | eeMo                               |
| Project Type       | Online Photo Booth Web Application |
| Version            | 1.0                                |
| Document Status    | Initial Draft                      |
| Development Status | Active Development                 |

## 2. Problem Statement

Long-distance friends and couples often struggle to create shared memories through interactive activities.

Traditional photo booths require participants to be physically present at the same location. Existing digital photo-taking tools do not necessarily recreate the experience of jointly selecting a photo booth frame, coordinating a session, and capturing memories together.

eeMo aims to provide a shared virtual photo booth where two participants can connect through a room, personalise their experience, agree on a photo frame, and capture photographs together.

## 3. Project Objectives

- Enable two participants to connect through a shared room.
- Provide a simple room creation and joining process.
- Allow individual personalisation.
- Synchronise important actions between participants.
- Provide a shared photo frame selection experience.
- Enable participants to capture and retake photographs.
- Create an enjoyable and accessible user experience.

## 4. Target Users

### Primary Users

- Long-distance couples.
- Friends living in different cities or countries.

### Secondary Users

- People interested in collaborative photography.
- Users looking for creative ways to create digital memories.

## 5. User Roles

| Role             | Responsibilities                                      |
| ---------------- | ----------------------------------------------------- |
| Room Creator     | Creates a room and shares its code.                   |
| Room Participant | Joins an existing room using its code.                |
| Player 1         | First participant in the shared photo booth session.  |
| Player 2         | Second participant in the shared photo booth session. |

Both players have equal participation rights within the photo booth session.

## 6. Functional Requirements

### FR-01: Room Creation

**Description:** The system shall allow a user to create a room for two participants.

**Priority:** Must Have

**Acceptance Criteria:**

- A user can select the Create Room option.
- The system generates a unique room code.
- The room code can be copied and shared.
- The room supports a maximum of two participants.

### FR-02: Room Joining

**Description:** The system shall allow another participant to join an existing room using its code.

**Priority:** Must Have

**Acceptance Criteria:**

- A user can select Join Room.
- The user can enter a room code.
- A valid room code allows entry into the corresponding room.
- Invalid or unavailable room codes are handled appropriately.

### FR-03: User Personalisation

**Description:** Participants shall be able to enter their names and select individual colours.

**Priority:** Must Have

**Acceptance Criteria:**

- Both participants can enter their names.
- Both participants can select from the available colours.
- A colour selected by one participant cannot be selected by the other.
- The selected name and colour are associated with the participant.

### FR-04: Ready Confirmation

**Description:** Both participants must confirm readiness before proceeding.

**Priority:** Must Have

**Acceptance Criteria:**

- Each participant can click Ready.
- The system tracks readiness independently.
- The next stage begins only after both participants are ready.
- The interface indicates the participation status of both players.

### FR-05: Photo Frame Selection

**Description:** The system shall provide photo booth frame options for participants.

**Priority:** Must Have

**Acceptance Criteria:**

- Participants can view available frames.
- Each participant can select a frame.
- The selected frame is recorded for each participant.

### FR-06: Shared Frame Agreement

**Description:** Both participants must select the same photo frame before proceeding.

**Priority:** Must Have

**Acceptance Criteria:**

- The system compares both participants' selected frames.
- Participants cannot proceed while their selections differ.
- The photo booth session proceeds when both selections match.

### FR-07: Photo Booth Session

**Description:** The system shall display the selected frame and session information.

**Priority:** Must Have

**Acceptance Criteria:**

- The selected frame is displayed.
- Both participants' names are visible.
- Individual photo counts are displayed.
- Photo capture controls are available.

### FR-08: Photo Capture

**Description:** Participants shall be able to capture photographs during the session.

**Priority:** Must Have

**Acceptance Criteria:**

- Participants can initiate photo capture.
- Captured photographs are associated with the appropriate frame slots.
- Photo counts update after successful captures.

### FR-09: Photo Retake

**Description:** Participants shall be able to retake photographs.

**Priority:** Must Have

**Acceptance Criteria:**

- A retake option is available.
- The participant can replace an unwanted photograph.
- The photo count and frame state remain consistent.

### FR-10: Final Photo Confirmation

**Description:** The system shall display a final confirmation popup when all photo frame slots are filled.

**Priority:** Must Have

**Acceptance Criteria:**

- The popup appears after all required photo slots are filled.
- Users can choose to accept the photographs.
- Users can choose the retake option.

## 7. Non-Functional Requirements

### NFR-01: Usability

The application should provide an intuitive interface that is easy to understand.

### NFR-02: Performance

Room interactions and photo booth updates should respond within a reasonable time under normal network conditions.

### NFR-03: Reliability

The application should handle participant disconnections and invalid room interactions gracefully.

### NFR-04: Compatibility

The application should support modern web browsers.

### NFR-05: Security

Room access and participant information should be handled securely.

### NFR-06: Maintainability

The codebase should be modular, readable, and documented.

### NFR-07: Responsiveness

The interface should adapt to different screen sizes.

## 8. Business Rules

| ID    | Rule                                                                   |
| ----- | ---------------------------------------------------------------------- |
| BR-01 | Each room is intended for exactly two participants.                    |
| BR-02 | A room code identifies the shared room.                                |
| BR-03 | Both participants must join before the shared session proceeds.        |
| BR-04 | Both participants must confirm readiness.                              |
| BR-05 | Both participants must select the same photo frame.                    |
| BR-06 | The same colour cannot be assigned to both participants.               |
| BR-07 | Final confirmation becomes available after all photo slots are filled. |

## 9. MoSCoW Prioritisation

| Priority         | Requirements                                         |
| ---------------- | ---------------------------------------------------- |
| Must Have        | FR-01 to FR-10                                       |
| Should Have      | Improved disconnection handling and session recovery |
| Could Have       | Additional frame designs and visual customisation    |
| Won't Have in V1 | To be confirmed after scope review                   |

The additional Should Have and Could Have items are proposed improvements, not confirmed V1 requirements.

## 10. Assumptions

- A room is designed for two participants.
- Both participants have access to a device with a camera.
- Both participants have an internet connection.
- Users grant camera permissions when required.
- Participants join using the same room code.

These assumptions require validation during development.

## 11. Constraints

- The application is currently running locally.
- The project has not yet been deployed.
- The initial version is being developed by an individual developer.
- The project has a limited initial development timeline and hosting budget.

## 12. Out of Scope

The following features are not confirmed for the initial version:

- Group photo booths with more than two participants.
- Public room discovery.
- Social media integration.
- User account management.
- Payment and subscription functionality.

## 13. Open Questions

1. Should photographs be stored permanently or only during the session?
2. Should the final photo strip be downloadable?
3. What should happen if one participant disconnects?
4. Should rooms expire automatically?
5. Should participants be able to restart an entire session?
6. Should photo capture happen simultaneously for both participants?
7. How many photographs should each frame contain?
8. Should the application support mobile devices with equal functionality?

## 14. Requirement Status

This document represents the initial requirements draft. Requirements and acceptance criteria will be refined as implementation details are reviewed and validated.
