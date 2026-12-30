# System Architecture

## 1. Overview

eeMo is a two-person online photo booth application designed to provide a shared photography experience for long-distance friends and couples.

The application follows a client-server approach. Two participants interact with the application through their browsers while sharing a common room.

The architecture is being documented based on the current project workflow. Internal implementation details will be verified through source-code inspection.

## 2. Architecture Objectives

The architecture aims to:

- Support two participants in a shared room.
- Synchronise important actions between participants.
- Maintain consistent session information.
- Support camera access and photo capture.
- Keep frontend and backend responsibilities organised.
- Allow future improvements without unnecessary complexity.

## 3. High-Level Architecture

```mermaid
flowchart TD
    A[Participant 1 Browser]
    B[Participant 2 Browser]
    C[Backend Server]
    D[Room Management]
    E[Session State]
    F[Photo Booth Interface]
    G[Photo Handling]

    A <--> C
    B <--> C
    C --> D
    C --> E
    A --> F
    B --> F
    F --> G
```

The diagram represents the proposed logical architecture. Actual communication protocols and module boundaries are pending source-code inspection.

## 4. Main System Components

### 4.1 Frontend

The frontend provides the user interface and handles participant interactions.

Responsibilities:

- Display the home page.
- Provide Create Room and Join Room options.
- Accept room codes.
- Collect participant names.
- Allow colour selection.
- Display readiness status.
- Display photo frame options.
- Provide photo capture and retake controls.
- Display the final photo confirmation popup.

### 4.2 Backend

The backend is responsible for server-side functionality.

Expected responsibilities:

- Create and manage rooms.
- Validate room joining requests.
- Track participant information.
- Maintain shared session state.
- Coordinate participant readiness.
- Manage shared frame selection.
- Support communication between participants.

The exact implementation will be confirmed after code inspection.

### 4.3 Room Management

Each room is designed for two participants.

Expected room information:

- Unique room code.
- Participant information.
- Participant readiness.
- Selected colours.
- Selected photo frame.
- Session status.

### 4.4 Photo Booth Module

The photo booth module handles the photography experience.

Responsibilities:

- Display the agreed photo frame.
- Access the participant's camera.
- Capture photographs.
- Maintain photo counts.
- Support retaking photographs.
- Display the final confirmation interface.

## 5. User Interaction Flow

```mermaid
flowchart TD
    A[Open eeMo] --> B{Choose an option}
    B -->|Create Room| C[Generate Room Code]
    B -->|Join Room| D[Enter Room Code]
    C --> E[Enter Name and Select Colour]
    D --> E
    E --> F[Both Participants Ready?]
    F -->|No| F
    F -->|Yes| G[Select Photo Frame]
    G --> H{Both Frames Match?}
    H -->|No| G
    H -->|Yes| I[Start Photo Booth]
    I --> J[Capture Photographs]
    J --> K{All Slots Filled?}
    K -->|No| J
    K -->|Yes| L[Final Confirmation]
    L --> M[Accept Photos or Retake]
```

## 6. Database Design

A final database has not yet been confirmed.

The following logical entities are proposed for investigation.

### Room

Potential attributes:

- room_id
- room_code
- room_status
- created_at

### Participant

Potential attributes:

- participant_id
- room_id
- participant_name
- selected_colour
- ready_status

### Session

Potential attributes:

- session_id
- room_id
- selected_frame
- session_status

### Photograph

Potential attributes:

- photo_id
- participant_id
- session_id
- photo_slot
- image_reference

These are conceptual entities, not confirmed database tables.

## 7. Request and Interaction Lifecycle

### Room Creation

1. A participant requests a new room.
2. The server generates a room code.
3. The room is created.
4. The room code is displayed to the creator.

### Room Joining

1. The second participant enters the room code.
2. The server validates the code.
3. The participant joins the corresponding room.
4. The shared room state is updated.

### Personalisation

1. Both participants enter their names.
2. Each participant selects a colour.
3. The system prevents duplicate colour assignments.
4. Both participants confirm readiness.

### Frame Selection

1. Both participants view the available frames.
2. Each participant selects a frame.
3. Their selections are compared.
4. The session proceeds when both selections match.

### Photography

1. The selected frame is displayed.
2. Participants capture photographs.
3. Photo counts are updated.
4. Participants can retake unwanted photographs.
5. Final confirmation appears after all slots are filled.

## 8. Real-Time Communication

Real-time synchronisation is an important architectural requirement.

The application needs to coordinate:

- Participant joining.
- Readiness updates.
- Colour selection.
- Frame selection.
- Photo session state.

The actual communication mechanism, including whether the application uses polling, WebSockets or another approach, must be verified.

## 9. Failure Scenarios

| Scenario                   | Expected Handling                                 |
| -------------------------- | ------------------------------------------------- |
| Invalid room code          | Display an error message.                         |
| Room already full          | Prevent another participant from joining.         |
| Participant disconnects    | Preserve or recover session state where possible. |
| Duplicate colour selection | Prevent the conflicting selection.                |
| Different frame selections | Prevent progression.                              |
| Camera permission denied   | Inform the participant.                           |
| Photo capture failure      | Allow the participant to retry.                   |
| Network interruption       | Handle reconnection and state consistency.        |

## 10. Architectural Risks

- Maintaining consistent state across two browsers.
- Handling simultaneous participant actions.
- Managing participant disconnections.
- Preventing duplicate room participation.
- Managing camera permissions.
- Handling image data and storage efficiently.
- Preventing stale room sessions.

## 11. Future Architectural Improvements

Potential improvements include:

- Persistent session recovery.
- Downloadable photo strips.
- Improved room lifecycle management.
- Additional photo frame templates.
- Production deployment.
- Better handling of network interruptions.

## 12. Architecture Status

**Status:** Initial Architecture Draft

The logical architecture is documented. The implementation-specific architecture will be updated after inspecting the existing frontend and backend source code.
