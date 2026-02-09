# Product Backlog (PBIs)

This page documents the **Product Backlog Items (PBIs)** for our CS 5500 Volttron project.

Each PBI represents a **feature-level capability** aligned with the project goal of
expanding write-access functionality in the Volttron Home Assistant Driver.

> **Note:**  
> GitHub Issues on the sprint board contain **condensed, implementation-focused**
> descriptions.  
> This wiki preserves the **full PBI specifications**, including user stories,
> acceptance criteria, risks, and definitions of done.

---

## PBI-1: Remote Lock Control for Home Security

**Priority:** Must Have  
**Estimated Story Points:** 13  
**Epic:** Home Security and Access Management  

### User Story
As a homeowner,  
I want to lock and unlock my smart door locks remotely through Volttron,  
so that I can manage home access securely even when I am not physically present.

### Description
This PBI extends the Home Assistant Driver to support **write access for lock entities**,
enabling remote lock/unlock operations and real-time lock state visibility via Volttron.

### Acceptance Criteria (Summary)
- Lock and unlock commands can be issued remotely
- Lock state is accurately reported
- Operations are confirmed and logged
- Clear error messages are provided on failure
- Safety considerations are respected for sensitive actions

### Dependencies
- Home Assistant configured with a compatible lock entity
- Lock supports remote operations via Home Assistant API

### Risks
- Lock malfunction could prevent access
- Network failure may block command execution
- Security-sensitive operations require careful handling

### Definition of Done
- Lock entities support remote lock/unlock
- State updates are accurate and timely
- Logging and error handling implemented
- Tests and documentation updated
- Feature reviewed and approved

🔗 **Sprint Board Issue:**  
[Link of the issue to this PBI in Sprint board](https://github.com/users/SL-blue/projects/1/views/1?filterQuery=&pane=issue&itemId=155483670&issue=SL-blue%7Cvolttron_5500_lan%7C3)

---

## PBI-2: Switch Control for Appliances and Outlets

**Priority:** Must Have  
**Estimated Story Points:** 8  
**Epic:** Energy Management and Convenience  

### User Story
As a homeowner,  
I want to turn switches on and off remotely through Volttron,  
so that I can control appliances, reduce energy waste, and improve convenience.

### Description
This PBI adds **write-access support for switch entities** in the Home Assistant Driver,
allowing users to remotely control outlets and appliance switches through Volttron.

### Acceptance Criteria (Summary)
- Switch entities can be turned on and off remotely
- Device state is accurately reflected in Volttron
- Multiple switches can be controlled reliably
- Errors are handled gracefully

### Dependencies
- Home Assistant configured with switch entities
- Network connectivity between Volttron and Home Assistant

### Risks
- Device state may become temporarily out of sync
- Network latency may delay updates

### Definition of Done
- Switch entities support on/off control
- Status updates are reliable
- Tests and documentation updated
- Feature reviewed and approved

🔗 **Sprint Board Issue:**  
[Link of the issue to this PBI in Sprint board](https://github.com/users/SL-blue/projects/1/views/1?filterQuery=&pane=issue&itemId=155483898&issue=SL-blue%7Cvolttron_5500_lan%7C4)

---

## PBI-3: Automated Schedules and Routines

**Priority:** Should Have  
**Estimated Story Points:** 18  
**Epic:** Home Automation and Lifestyle  

### User Story
As a homeowner,  
I want to create recurring routines and one-time scheduled actions,  
so that my home can automatically adapt to my daily routines and special events.

### Description
This PBI introduces **time-based automation** to the Volttron Home Assistant Driver,
allowing scheduled execution of write-access commands on supported entities.

Both **recurring routines** and **one-time schedules** are supported.

### Acceptance Criteria (Summary)
- Users can create recurring and one-time schedules
- Scheduled actions execute at the correct time
- Partial failures do not block other actions
- Execution history is recorded
- Schedules persist across system restarts

### Dependencies
- Completion of PBI-1 (Lock Control)
- Completion of PBI-2 (Switch Control)
- Reliable scheduling and persistence mechanism

### Risks
- Timezone or clock drift issues
- Conflicting schedules
- Silent failures if not logged properly

### Definition of Done
- Scheduling engine implemented
- Schedules execute reliably
- Editing, enabling, and disabling supported
- Tests and documentation updated
- Feature reviewed and approved

🔗 **Sprint Board Issue:**  
[Link of the issue to this PBI in Sprint board](https://github.com/users/SL-blue/projects/1/views/1?filterQuery=&pane=issue&itemId=155484126&issue=SL-blue%7Cvolttron_5500_lan%7C5)

---

## Future PBIs

Additional PBIs may be added as the project evolves, such as:
- Support for additional Home Assistant entity types
- Advanced automation conditions
- Improved observability and monitoring

These items are intentionally **out of scope** for the current iteration.
