# Technology Stack and Investigation

## 1. Project Overview

**Project Name:** eeMo

**Project Type:** Two-Person Online Photo Booth Web Application

This document records the technologies used or being investigated for the development of eeMo.

The technology stack should prioritise simplicity, maintainability, affordability, and suitability for an individual developer.

## 2. Technology Selection Criteria

The following criteria guide technology selection:

- Ease of learning and implementation.
- Compatibility with the existing codebase.
- Development speed.
- Performance and reliability.
- Hosting and maintenance costs.
- Availability of official documentation.
- Support for real-time communication.
- Future scalability.

## 3. Current Technology Investigation

| Layer                   | Technology                                    | Status                       |
| ----------------------- | --------------------------------------------- | ---------------------------- |
| Frontend                | HTML                                          | Observed in existing project |
| Styling                 | CSS                                           | Observed in existing project |
| Client-side Logic       | JavaScript                                    | Observed in existing project |
| Backend                 | Python                                        | Observed in existing project |
| Server                  | Python HTTP server (implementation to verify) | Under investigation          |
| Database                | Not yet confirmed                             | Pending                      |
| Real-time Communication | Not yet confirmed                             | Pending                      |
| Version Control         | Git                                           | To verify                    |
| Deployment              | Not deployed                                  | Pending                      |

## 4. Technology Evaluation

### 4.1 Frontend

**Current approach: HTML, CSS and JavaScript**

Advantages:

- Simple development setup.
- No mandatory frontend framework.
- Direct control over page structure and styling.
- Suitable for lightweight web applications.

Alternatives:

- React: Component-based architecture and reusable UI.
- Vue.js: Progressive framework with a relatively simple learning curve.
- Vanilla JavaScript: Minimal dependencies and direct browser functionality.

The final frontend decision should consider the existing implementation and future requirements.

### 4.2 Backend

**Current approach: Python**

Advantages:

- Readable syntax.
- Large ecosystem.
- Suitable for implementing server-side functionality.

Alternatives:

- Flask: Lightweight Python web framework.
- FastAPI: Python framework with built-in API documentation support.
- Node.js with Express: JavaScript-based backend development.

The exact server implementation and framework will be verified through source-code inspection.

### 4.3 Real-Time Communication

Real-time communication is important because both participants must see shared room updates.

Potential technologies:

**WebSockets**

- Supports two-way communication.
- Suitable for synchronising participant actions.
- Requires connection and disconnection handling.

**Socket.IO**

- Provides event-based communication.
- Includes reconnection mechanisms.
- Requires compatible client and server libraries.

**Polling**

- Periodically checks for updates.
- Easier to understand initially.
- May introduce additional network requests and delays.

A final selection will be made after reviewing the existing room synchronisation implementation.

### 4.4 Database

Potential options:

- SQLite: Lightweight relational database.
- PostgreSQL: Relational database suitable for more complex applications.
- MongoDB: Document-oriented database.

The database requirement and selection remain under investigation.

### 4.5 Hosting and Deployment

The application currently runs locally and has not been deployed.

Potential hosting considerations:

- Frontend hosting.
- Backend hosting.
- Persistent server connections.
- Storage requirements.
- Hosting costs.

Deployment options will be evaluated after the architecture is finalised.

## 5. Development Complexity

| Technology               | Complexity     |
| ------------------------ | -------------- |
| HTML, CSS and JavaScript | Low to Medium  |
| Python backend           | Medium         |
| WebSockets               | Medium to High |
| Database integration     | Medium         |
| Deployment               | Medium         |

Complexity estimates are preliminary and depend on the selected implementation.

## 6. Cost Considerations

The initial development should prioritise free development tools and low-cost hosting options.

Potential ongoing costs include:

- Backend hosting.
- Database hosting.
- Image storage.
- Network bandwidth.

Actual costs will depend on the final deployment architecture and usage.

## 7. Compatibility Considerations

- Frontend and backend communication must use compatible request formats.
- Real-time communication libraries must support the selected server environment.
- Camera access requires browser permission and a secure context, such as HTTPS in production.
- Deployment infrastructure must support the application's communication requirements.

## 8. Final Technology Decisions

Final decisions will be documented after:

1. Inspecting the existing source code.
2. Identifying the current backend implementation.
3. Reviewing the room synchronisation mechanism.
4. Evaluating alternatives.
5. Confirming deployment requirements.

## 9. References

Official documentation will be added for the technologies selected:

- MDN Web Docs: https://developer.mozilla.org/
- Python Documentation: https://docs.python.org/3/
- React Documentation: https://react.dev/
- Flask Documentation: https://flask.palletsprojects.com/
- FastAPI Documentation: https://fastapi.tiangolo.com/
- PostgreSQL Documentation: https://www.postgresql.org/docs/
- Socket.IO Documentation: https://socket.io/docs/v4/

## 10. Document Status

**Status:** Initial Technology Investigation

This document is subject to revision after reviewing the existing implementation and confirming the final technology stack.
