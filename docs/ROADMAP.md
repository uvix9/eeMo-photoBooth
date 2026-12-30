# eeMo – Project Roadmap

## 1. Overview

This roadmap outlines the planned development of eeMo, a two-person online photo booth application.

Development will be divided into phases so that the core experience is completed before introducing additional features.

The roadmap may change as requirements are clarified and technical decisions are finalised.

## 2. Development Phases

### Phase 1: Project Discovery and Planning

**Status:** Completed

Tasks:

- Define the problem eeMo aims to solve.
- Identify target users.
- Define the main user journey.
- Identify functional and non-functional requirements.
- Create initial project documentation.
- Identify technical decisions that need further investigation.

### Phase 2: Project Foundation

**Status:** In Progress

Tasks:

- Organise the project structure.
- Review the existing source code.
- Confirm frontend and backend technologies.
- Configure environment variables.
- Establish coding conventions.
- Configure basic testing and error handling.
- Verify that the application starts correctly.

### Phase 3: Room Management

**Status:** Planned

Tasks:

- Implement room creation.
- Generate unique room codes.
- Implement room joining.
- Validate room codes.
- Enforce the two-participant limit.
- Handle invalid or unavailable rooms.

### Phase 4: Participant Personalisation

**Status:** Planned

Tasks:

- Allow participants to enter their names.
- Provide colour selection.
- Prevent duplicate colour assignments.
- Implement individual Ready controls.
- Proceed only when both participants are ready.

### Phase 5: Photo Frame Selection

**Status:** Planned

Tasks:

- Display available photo frames.
- Allow both participants to select a frame.
- Check whether both selections match.
- Proceed when both participants agree.

### Phase 6: Photo Booth Implementation

**Status:** Planned

Tasks:

- Display the selected photo frame.
- Show participant names.
- Track individual photo counts.
- Implement photograph capture.
- Implement retake functionality.
- Track completed photo slots.

### Phase 7: Final Review

**Status:** Planned

Tasks:

- Display a final review popup.
- Allow participants to accept their photographs or retake them.
- Improve the final photo presentation.
- Investigate photo download and storage requirements.

### Phase 8: Testing and Quality Assurance

**Status:** Planned

Tasks:

- Test room creation and joining.
- Test two-participant interactions.
- Test frame agreement.
- Test photo capture and retakes.
- Test invalid inputs and failure scenarios.
- Test using two separate browser sessions.
- Check responsive behaviour.
- Fix identified bugs.

### Phase 9: Deployment

**Status:** Planned

Tasks:

- Select a suitable hosting platform.
- Configure production environment variables.
- Deploy the frontend and backend.
- Verify the production application.
- Test room functionality after deployment.
- Document deployment instructions.

## 3. Future Enhancements

These features are ideas for future versions, not confirmed V1 requirements.

- Downloadable photo strips.
- More frame designs and themes.
- Customisable photo booth backgrounds.
- Additional visual effects and filters.
- Improved mobile experience.
- Temporary photo galleries.
- Session sharing options.

## 4. Development Priorities

| Priority | Focus                                  |
| -------- | -------------------------------------- |
| High     | Reliable two-person room functionality |
| High     | Shared participant state               |
| High     | Frame selection and agreement          |
| High     | Photo capture and retakes              |
| Medium   | Responsive design                      |
| Medium   | Error handling and testing             |
| Later    | Deployment and additional enhancements |

## 5. Completion Criteria

The initial version of eeMo will be considered ready for release when:

- Two participants can enter the same room.
- Both participants can complete the personalisation and Ready steps.
- Both participants can agree on a photo frame.
- The photo booth session works as expected.
- Participants can capture and retake photographs.
- The application handles common errors.
- The application has been tested in separate browser sessions.
- The application is deployed and accessible online.

## 6. Document Status

**Status:** Initial Development Roadmap

This roadmap represents the intended development sequence. Phase statuses must be updated as work is completed and verified.
