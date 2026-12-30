# Development Best Practices

## 1. Introduction

This document defines the coding standards, development practices, testing guidelines, and security considerations followed during the development of eeMo.

The objective is to maintain a codebase that is readable, reliable, secure, and easy to maintain.

## 2. Code Quality Standards

- Write clean and readable code.
- Use meaningful variable, function, and class names.
- Keep functions focused on a single responsibility.
- Avoid unnecessary code duplication.
- Use consistent indentation and formatting.
- Remove unused variables and functions.
- Add comments where the implementation requires clarification.
- Avoid unnecessary complexity.

## 3. Frontend Development Practices

- Maintain a clear separation between HTML structure, CSS styling, and JavaScript functionality where practical.
- Use reusable components or functions where appropriate.
- Keep user interface behaviour consistent.
- Validate user inputs before processing them.
- Handle browser permission errors gracefully.
- Ensure the interface works across different screen sizes.
- Provide clear feedback when an action succeeds or fails.

## 4. Backend Development Practices

- Keep server-side responsibilities separate from frontend responsibilities.
- Validate incoming requests.
- Handle invalid room codes appropriately.
- Prevent more than two participants from joining a room.
- Maintain consistent room and session state.
- Handle unexpected server errors gracefully.
- Avoid exposing sensitive information in error messages.

## 5. Real-Time Synchronisation

Since eeMo supports two participants in a shared session, synchronisation is important.

Development guidelines:

- Maintain consistent room state.
- Validate participant actions on the server where applicable.
- Prevent conflicting colour assignments.
- Ensure both participants agree on the selected frame.
- Handle simultaneous requests safely.
- Consider network interruptions and reconnection scenarios.

## 6. Security Practices

- Never commit secret keys or credentials.
- Store environment-specific configuration separately.
- Validate and sanitise user inputs.
- Restrict access to valid rooms.
- Avoid exposing internal server errors.
- Use HTTPS in production.
- Request camera permissions only when needed.
- Handle participant information responsibly.

## 7. Error Handling

The application should handle common errors, including:

- Invalid room codes.
- Full or expired rooms.
- Missing participant information.
- Camera access denial.
- Photo capture failures.
- Network interruptions.
- Unexpected server errors.

Users should receive understandable error messages instead of technical stack traces.

## 8. Testing Practices

Testing should be performed throughout development.

### Functional Testing
Verify that each major feature behaves according to its requirements.

### Integration Testing
Verify communication between frontend and backend components.

### Two-Participant Testing
Test the application using two separate browser sessions to verify shared room behaviour.

### Error Testing
Test invalid room codes, full rooms, camera permission failures, and network interruptions.

### Regression Testing
Verify that existing functionality continues to work after modifications.

## 9. Version Control

- Use Git to track source-code changes.
- Write meaningful commit messages.
- Keep commits focused on specific changes.
- Avoid committing generated files unnecessarily.
- Never commit `.env` files containing actual secrets.
- Maintain a clean and understandable repository structure.

## 10. Documentation Standards

- Keep project documentation updated.
- Use consistent Markdown formatting.
- Assign unique identifiers to functional requirements.
- Record important technical decisions.
- Document installation and execution commands.
- Clearly distinguish planned features from implemented features.

## 11. Dependency Management

- Install only necessary dependencies.
- Review package documentation before integration.
- Avoid unnecessary libraries.
- Check compatibility before upgrading dependencies.
- Keep dependency versions reproducible.

## 12. Maintainability

- Organise code into logical modules.
- Avoid tightly coupled components.
- Keep configuration separate from business logic.
- Prefer simple solutions over unnecessary abstractions.
- Update documentation whenever important implementation decisions change.

## 13. Development Philosophy

The project follows these principles:

1. Understand the requirement before implementation.
2. Plan changes before modifying files.
3. Prefer simple and maintainable implementations.
4. Test important functionality.
5. Review changes before considering them complete.
6. Document technical decisions.
7. Avoid implementing features outside the agreed scope.

## 14. Conclusion

Following these practices will help maintain the quality, reliability, and long-term maintainability of the eeMo application.