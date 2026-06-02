05.05 TA Meeting Summary
The team reviewed the status of Sprint 2 user stories and identified frontend/UI integration as the main remaining blocker across several stories. Most backend and database tasks are already completed, while many unfinished tasks involve wiring the UI to existing hooks and features.

User Story Updates
US 2.1 – Equipment Availability List
Backend logic and tests are mostly complete.
Main blocker is connecting the occupancy hook to the frontend UI.
TA suggested potentially reducing scope or simplifying the UI if needed to ensure delivery this sprint.
Team agreed this story has the highest priority because Sprint 3 depends on the availability visualization feature.
US 2.2 – Workout Session Tracking
Core functionality is mostly complete.
Remaining issues are frontend-related integration tasks.
US 2.3 – Real-Time Session Broadcast
Some work was already implemented in another form, creating duplicate functionality.
Remaining work mainly involves testing and reconnection logic.
Considered a strong candidate for completion this sprint.
US 2.4 – Mark Session Finished
Feature implementation is essentially done.
Remaining task is writing tests.
Heidi volunteered to move the remaining ticket into progress to ensure completion before sprint end.
Hourly Occupancy Documentation
Moved to Sprint 4 due to overlap with similar future tasks.

-
Sprint Priorities:
US 2.1 availability list implementation
US 2.4 completion
US 2.3 if time permits

The team discussed balancing workload against available sprint bandwidth and focusing on features most critical for Sprint 3.

Demo & Deployment Discussion
After shifting workouts/exercises logic, the frontend is not fully wired yet, causing some UI breakage.
No deployment updates were available during the meeting.

Process & Documentation Requirements
The TA emphasized several documentation requirements for the course:
Create a generalized Definition of Done document for both:
User stories
Tasks
Store documentation in the repository’s docs folder.
Create a Coding Standards document based on existing industry standards (Google, Airbnb, etc.) for TypeScript/JavaScript projects.

Testing Discussion
Jeongmin explained the team’s current testing strategy:
Backend security testing simulating malicious or unauthorized database actions.
Integration-style tests verifying frontend updates correctly reflect database changes.
Using the Jest testing framework.
The TA encouraged:
Expanding into integration/E2E testing
Learning test-driven development
Continuing to improve automated testing quality.
Additional TA Advice
The TA recommended:
Reading Clean Code by Robert Martin
Learning software architecture, design patterns, and AI agent orchestration
Participating actively in discussions because modern interviews increasingly value architecture/design knowledge alongside coding ability.