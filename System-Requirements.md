
## Table of Contents

- [Functional Requirements](#Functional-Requirements)
- [Use-Case Diagrams](#Use-Case-Diagrams)
- [User-Stories](#User-Stories)
- [Quality-Requirements](#Quality-Requirements)

***

# Functional Requirements

1. Be able to design and save the 2D floor layout of an event space.
   - Should be able to design, save and load multiple layouts.
   - The floor layouts should be according to scale.
   - The exhibitions, with names/titles should be positioned on the 2D floor layout.
2. Show a dashboard for participation trends.
   - Estimated counts of total participation during a time.
   - Estimate current participation.
   - Trend graph of participation from a configured event start time up to current time.
   - Heat map of where participation is most dense on the floor.
3. Device counting
   - Bluetooth devices should be used to detect the unique relevant connectivity-enabled devices on the event floor.
   - The devices should be able to communicate detections of devices to the main system.
   - The main system should estimate location through signal-strength triangulation techniques and map it to the designed 2D event floor layout.
4. Configuration
   - Be able to configure system settings through a configuration page.
5. Diagnostics
   - Show the status of Bluetooth scanning devices.
6. Authentication
   - Users of the application should be authenticated through Google accounts.
   - Role-based access should determine the abilities of a user to interact with the application (authorization):
   - Admin - Should be able to manage all events and manage the roles of other users.
   - Event Manager – Should be able to edit floor plans and configuration and view diagnostics.
   - Viewer – Should be able to view the real-time dashboard.
   - Basic user management should be included to grant authenticated users access to the relevant resources

## Use-Case Diagrams

## User Stories

# Quality Requirements