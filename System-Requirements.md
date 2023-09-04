
## Table of Contents

- [Functional Requirements](#Functional-Requirements)
- [Use-Case Diagrams](#Use-Case-Diagrams)
- [User-Stories](#User-Stories)
- [Quality-Requirements](#Quality-Requirements)

***

# Functional Requirements

1. **Be able to design and save the 2D floor layout of an event space.**
   - Should be able to design, save and load multiple layouts.
   - The floor layouts should be according to scale.
   - The exhibitions, with names/titles should be positioned on the 2D floor layout.
2. **Show a dashboard for participation trends.**
   - Estimated counts of total participation during a time.
   - Estimate current participation.
   - Trend graph of participation from a configured event start time up to current time.
   - Heat map of where participation is most dense on the floor.
3. **Device counting**
   - Bluetooth devices should be used to detect the unique relevant connectivity-enabled devices on the event floor.
   - The devices should be able to communicate detections of devices to the main system.
   - The main system should estimate location through signal-strength triangulation techniques and map it to the designed 2D event floor layout.
4. **Configuration**
   - Be able to configure system settings through a configuration page.
5. **Diagnostics**
   - Show the status of Bluetooth scanning devices.
6. **Authentication**
   - Users of the application should be authenticated through Google accounts.
   - Role-based access should determine the abilities of a user to interact with the application (authorization):
   - Admin - Should be able to manage all events and manage the roles of other users.
   - Event Manager – Should be able to edit floor plans and configuration and view diagnostics.
   - Viewer – Should be able to view the real-time dashboard.
   - Basic user management should be included to grant authenticated users access to the relevant resources

## Use-Case Diagrams

## User Stories

# Quality Requirements

1. **Privacy**
   - Because we store the locations of Bluetooth devices in our system, there may be a privacy concern. To solve this, we do not store the Bluetooth device ids, but store an anonymous id that we assign ourselves from a hashtable of BluetoothID to AnonymousID that we delete after the event has concluded, thereby not being able to track devices from event to event or saving private data.
2. **Accuracy**
   - Though accuracy is not the main focus of the system, if the system is too inaccurate, we may not be able to accurately track devices and thereby not be able to accurately create heatmaps, flow-maps or participation numbers for the users to use.
3. **Performance**
   - Because we deal with such large amounts of data, performance is of great importance to enable live viewing of the generated data and maps.
4. **Security**
   - Due to the project saving data from events to enable the viewing of historic events, security is of the utmost importance. To facilitate this level of security, we will have 3 roles that are authenticated by Google Auth, thereby leaving the security to a much more qualified vendor. (Note: this is required by our client and is not just a way for us to avoid work).
5. **Usability**
   - Users of any technical level should be able to comfortably use the application without needing a crash course or tutorial.