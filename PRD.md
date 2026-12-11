# Product Requirements Document (PRD) — StyleHub

## 1. Product Summary
StyleHub is a Flutter Android application for booking salon services across multiple branches, backed by Firebase.

## 2. Problem
Customers need a convenient way to discover the salon's branch/service offering and arrange an appointment. Confirm the exact supported discovery and booking behavior from the app.

## 3. Users
Identify the actual roles in the product, such as customer, branch staff or administrator, only if those roles are implemented.

## 4. User Stories
- As a customer, I can view the available branch information, if supported.
- As a customer, I can choose an available service and appointment slot, if supported.
- As a customer, I can submit and review a booking, if supported.
- As an authorized staff member, I can manage bookings, if supported.

Replace conditional stories with the exact implemented capabilities.

## 5. Functional Requirements
For each feature, document its user story, preconditions, main flow, validation, success state and failure state. At minimum, describe the implemented multi-branch booking flow and any account, service catalogue, appointment management or notification features that exist.

## 6. Non-Functional Requirements
- Android usability and responsive layouts.
- Secure Firebase rules and access control.
- Reliable handling of connectivity interruptions.
- Clear booking status and confirmation feedback.
- Maintainable Flutter code and documented configuration.

## 7. Acceptance Criteria
- App builds and launches using documented setup steps.
- Firebase configuration is reproducible without exposing secrets.
- The primary implemented booking journey works end to end.
- Invalid booking data is rejected.
- Loading, empty, success and error states are handled.
- Database access follows documented security rules.

## 8. Success Metrics
Potential measures include successful booking completion rate, booking error rate and time to complete the main booking journey. Collect real measurements before publishing numerical claims.

## 9. Release Checklist
- [ ] Screens and features match the shipped app
- [ ] Branch/service/booking rules documented
- [ ] Firebase services and schema documented
- [ ] Security rules reviewed
- [ ] Android build instructions included
- [ ] Screenshots or demo video included
- [ ] Known limitations listed
