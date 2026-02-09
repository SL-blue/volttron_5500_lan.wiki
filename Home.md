# Volttron Home Assistant Integration Project

Welcome to the documentation Wiki for our **CS 5500 Volttron Project**. This space captures the design, planning, backlog, and development process for expanding the Home Assistant Driver in Volttron.

This wiki is organized to support both team members and course graders in understanding how our work is structured and how it connects back to the original course goals.

---

### Content of the Wiki

- [**Project Overview**](https://github.com/SL-blue/volttron_5500_lan/wiki#-project-overview) — Scope, goals, and high-level description  
- [**Product Backlog**](https://github.com/SL-blue/volttron_5500_lan/wiki/Product-Backlog(PBIs)) — Detailed PBI specifications  
- [**Sprint & Process**](https://github.com/SL-blue/volttron_5500_lan/wiki/Sprint-&-Process) — Our Scrum workflow, sprint planning, and conventions  
- [**Documentation & References**](https://github.com/SL-blue/volttron_5500_lan/wiki#-references) — Links and reference material  
- **(Stubs for Future Content)** — Architecture, Testing Strategy, Decisions & Lessons Learned

---

### 📎 Useful Links

- [**Repository**](https://github.com/SL-blue/volttron_5500_lan) 
- [**Sprint Board**](https://github.com/users/SL-blue/projects/1) 
- [**Instructor Project Description**](https://github.com/cs5500-01-sp26/volttron/wiki/CS-5500-Project-Description)

---

### Course Context

This project is part of *CS 5500 Software Engineering* (Spring 2026). Our focus is on real-world software engineering practices, including:

- Collaborative project planning using Scrum
- Design patterns, refactoring, and clean code
- Python and API development
- Using AI tools to support understanding and development

---

# 📌 Project Overview

This page summarizes the goals, scope, and motivation for our Volttron Home Assistant integration project as part of *CS 5500*.

---

## Background

Volttron is an open-source platform for building energy management that integrates with devices and systems such as smart thermostats, sensors, and building infrastructure. The platform uses loosely coupled components called *agents* to enable data collection, control, and automation across diverse environments.

The **Home Assistant Driver** within Volttron acts as an interface between the Volttron platform and Home Assistant-managed devices. While the driver currently supports reading points and limited control functions, its write-access functionality is restricted to only a subset of device types. :contentReference[oaicite:0]{index=0}

---

## Project Goal

Our objective for this CS 5500 project is to **enhance the write-access capability** of the existing Home Assistant Driver so that it supports a broader set of device types beyond what is currently possible. :contentReference[oaicite:1]{index=1}

Key components of the project include:

1. **Extend write access** in the Home Assistant Driver to additional device types such as locks, switches, and others. :contentReference[oaicite:2]{index=2}  
2. **Update integration tests** to cover expanded functionality. :contentReference[oaicite:3]{index=3}  
3. **Enhance documentation** for the driver and its use cases. :contentReference[oaicite:4]{index=4}  
4. **Stretch Goal:** Validate expanded functionality on a live Home Assistant instance using real devices. :contentReference[oaicite:5]{index=5}

---

## Scope

**In-Scope**
- Adding write-access control for a broader set of Home Assistant entities
- Updating test coverage for the expanded driver
- Improving documentation

**Out-of-Scope (for this phase)**
- New UI interfaces outside of driver API functions
- Device discovery or provisioning workflows
- Integration with external automation platforms beyond Home Assistant

---

## Definitions

- **Home Assistant:** An open-source home automation platform for managing connected devices.  
- **Write Access:** The ability to change a device’s state or configuration (e.g., turning on a switch, locking a door) through the Volttron platform via the Home Assistant Driver.  
- **Volttron Driver Framework:** A mechanism within Volttron that handles device communication and data exchange. :contentReference[oaicite:6]{index=6}

---

## 📎 References

- [Home Assistant API Documentation](https://developers.home-assistant.io)  
- [Home Assistant Entity Object Documentation](https://developers.home-assistant.io)  
- [Volttron Home Assistant Driver Documentation](https://volttron.readthedocs.io/en/main/agent-framework/driver-framework/home-assistant/HomeAssistantDriver.html)

---

## Structure of the Wiki

- **Product Backlog:** Full PBI detail with acceptance criteria  
- **Sprint & Process:** Scrum conventions and iteration planning  
- **Documentation & References:** External docs and project references  
- **Architecture:** Design notes and system structure (to be developed)

