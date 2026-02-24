VOLTTRON is an open-source distributed sensing and control platform that allows agents to monitor and control physical devices through a driver framework. The HomeAssistantDriver (HAD) serves as an **adapter layer** between VOLTTRON's register-based point abstraction and Home Assistant's entity/domain/service architecture, enabling VOLTTRON agents to read and write device states through Home Assistant's REST API.

Home Assistant (HA) is a smart home hub that supports thousands of compatible devices. It represents physical devices as **entities** (e.g., `switch.kitchen_light`, `lock.front_door`), each belonging to a **domain** (e.g., `switch`, `lock`) and exposing standardized **services** (e.g., `switch.turn_on`, `lock.unlock`) for external control.

The core architecture flow is:

```python
VOLTTRON Agent
    ↓
PlatformDriverAgent
    ↓
HomeAssistantDriver (HAD)
    ↓
HA REST API (/api/services/<domain>/<service>)
    ↓
HA Entity → HA Device Integration → Physical Device
```

HAD currently supports reading entity states and writing control commands for the `light` and `climate` domains. The driver can be extended to support additional HA entity domains by implementing the appropriate service mappings in the driver.

---

## **Scope**

This design covers:

- Adding write-access support for HA `lock` entities (PBI-1)
- Adding write-access support for HA `switch` entities (PBI-2)
- Implementing a domain handler architecture to replace the existing if/elif chain
- Relocating existing `light` and `climate` logic into their respective handler classes
- PBI-3 design considerations (Daily Routines for Automated Home Control)

**Out of scope:**

- Modifications to the Platform Driver Agent, VOLTTRON message bus, or config store
- Modifications to Home Assistant core or integrations
- Automatic discovery of entities from Home Assistant
- Adding support for any new HA domains beyond lock and switch in this sprint.
    - Existing domains (light, climate, input_boolean) will be preserved and internally refactored into handler classes without changing external behavior.
- WebSocket-based or push-based control mechanisms

---

## **Goals and Non-Goals**

### **Goals**

- Enable HAD to write control commands to HA lock entities via `lock.lock` and `lock.unlock`
- Enable HAD to write control commands to HA switch entities via `switch.turn_on` and `switch.turn_off`
- Normalize HA entity states into consistent VOLTTRON point values
- Replace the existing if/elif chain with a domain handler architecture that aligns with HA's domain/service model and resolves OCP and SRP violations
- Maintain full backward compatibility — existing light and thermostat configurations must continue working without any changes
- Ensure safe and reliable interaction with the HA REST API

### **Non-Goals**

- Add support for any device types beyond locks and switches in this sprint
- Implement automatic discovery of HA entities or services
- Implement real-time state updates via WebSocket
- Implement advanced HA lock features (e.g., code management, jam recovery)

---

## **Current Design and Its Problems**

Every VOLTTRON driver Interface class must implement four core methods. The HomeAssistantDriver currently implements them as follows:

| **Method** | **Purpose** | **Current Behavior** |
| --- | --- | --- |
| `configure()` | Called at startup with config data | Stores IP, port, and access token for the HA REST API |
| `get_point(point_name)` | Read one data point | Calls `GET /api/states/<entity_id>` and returns the state or attribute |
| `_set_point(point_name, value)` | Write one data point | Calls HA service API — currently handles `light` and `climate` domains only |
| `_scrape_all()` | Read all data points at once | Iterates all registered points, calls `get_point()` for each, returns a dictionary |

### **Problem: if/elif chain in `_set_point()`**

Write-access is currently handled by a single method that uses an if/elif chain to route commands:

```python
def _set_point(self, point_name, value):
    register = self.get_register_by_name(point_name)
    if register.read_only:
        raise IOError("Trying to write to a point configured read only: " + point_name)
    register.value = register.reg_type(value)
    entity_point = register.entity_point

    if "light." in register.entity_id:
        if entity_point == "state":
            if isinstance(register.value, int) and register.value in [0, 1]:
                if register.value == 1:
                    self.turn_on_lights(register.entity_id)
                elif register.value == 0:
                    self.turn_off_lights(register.entity_id)
            else:
                raise ValueError("State value should be an integer of 1 or 0")
    elif "input_boolean." in register.entity_id: ...
    elif "climate." in register.entity_id: ...
    else:
        raise ValueError("Unsupported entity_id")  # locks and switches hit this today
```

### **Problem: if/elif chain in `_scrape_all()`**

The same pattern exists in `_scrape_all()` for reading and interpreting data:

```python
def _scrape_all(self):
    result = {}
    for register in read_registers + write_registers:
        entity_data = self.get_entity_data(entity_id)
        if "climate." in entity_id:
            # thermostat-specific reading logic...
        elif "light." or "input_boolean." in entity_id:
            # light-specific reading logic...
        else:
            # generic fallback
    return result
```

### **Why this is a problem**

Every future device type requires editing both `_set_point()` and `_scrape_all()` and inserting new elif blocks. This violates two well-established software engineering principles:

- **Open/Closed Principle (OCP):** Code should be open for extension but closed for modification. Every new device type forces modification of methods that were already working and tested, risking accidental breakage.
- **Single Responsibility Principle (SRP):** A method should have one job. Currently `_set_point()` is responsible for the control logic of every device type.

Additionally, the if/elif chain does not align with HA's own architecture, where each domain has its own distinct set of services. The handler pattern proposed below mirrors this domain-based separation.

---

## **Proposed Design**

### **Overview**

This design introduces a **domain handler architecture** that replaces the if/elif chain with isolated, domain-specific handler classes. Each handler is responsible for translating VOLTTRON point operations into HA service calls for its domain.

This approach:

- Aligns with HA's entity/domain/service architecture
- Resolves the OCP and SRP violations
- Makes `_set_point()` and `_scrape_all()` into clean dispatchers that never need to change again
- Allows adding new device types by writing a new handler class and adding one line to a dictionary

---

### Handler Lifecycle Management

Handler instances may be created either per-operation or cached per domain. To improve efficiency and reduce redundant initialization, our designed implementation is to create handler instances once during driver configuration and reuse them:

```python
self.handlers = {
    domain: handler_class(
        self.ip_address,
        self.port,
        self.access_token
    )
    for domain, handler_class in HANDLERS.items()
}
```

`_set_point()` and `_scrape_all()` then retrieve handlers from this dictionary instead of constructing new instances. This reduces object creation overhead and improves performance when managing large numbers of entities.

---

### **Handler Interface**

Each handler provides three methods:

<table>
  <thead>
    <tr>
      <th><strong>Method</strong></th>
      <th><strong>Purpose</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>set_point(entity_id, entity_point, value)</code></td>
      <td>
        Translate a VOLTTRON write into an HA service call.<br><br>
        <strong>Responsibilities:</strong>
        <ul>
          <li>Validate domain-specific value constraints</li>
          <li>Validate supported entity_point</li>
          <li>Map value to HA service call</li>
          <li>Invoke Home Assistant REST API via <code>_call_service()</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><code>scrape(entity_id, entity_point, entity_data)</code></td>
      <td>Normalize HA entity data into a VOLTTRON point value</td>
    </tr>
    <tr>
      <td><code>validate(value)</code></td>
      <td>
        Each handler must validate the type and range of input values before executing any operation.<br><br>
        For consistency across binary device domains (<code>switch</code>, <code>light</code>, <code>lock</code>), the following convention is used:
        <ul>
          <li><code>1</code> represents the active or enabled state (e.g., <code>"on"</code> for switch/light, <code>"locked"</code> for lock)</li>
          <li><code>0</code> represents the inactive or disabled state (e.g., <code>"off"</code> for switch/light, <code>"unlocked"</code> for lock)</li>
        </ul>
        Accordingly, <code>LockHandler</code> must only accept values <code>{0, 1}</code>.<br><br>
        Any other value must raise a validation error and must not be forwarded to Home Assistant. This ensures consistent behavior across device types and prevents unintended or unsafe operations.
      </td>
    </tr>
  </tbody>
</table>

### **Handler Classes**

Each device type owns its logic in its own isolated class. All handler classes inherit from `BaseHandler` and must implement its three abstract methods: `validate()`, `set_point()`, and `scrape()`.

```python
class BaseHandler:
    # Abstract basic handler class
    def validate(self, value):
        raise NotImplementedError

    def set_point(self, entity_id, entity_point, value):
        raise NotImplementedError

    def scrape(self, entity_id, entity_point, entity_data):
        raise NotImplementedError

class LockHandler(BaseHandler):
    VALID_VALUES = {0, 1}

    def validate(self, value):
        if value not in self.VALID_VALUES:
            raise ValueError(
                f"Invalid lock value: {value}. Must be 0 (unlock) or 1 (lock)."
            )

    def set_point(self, entity_id, entity_point, value):
        self.validate(value)

        if entity_point != "state":
            raise ValueError(
                f"Unsupported entity_point '{entity_point}' for lock"
            )

        service = "lock" if value == 1 else "unlock"

        _call_service("lock", service, entity_id)

class SwitchHandler(BaseHandler):
    def set_point(self, entity_id, entity_point, value):
        # switch write logic: 1 → switch.turn_on, 0 → switch.turn_off

    def scrape(self, entity_id, entity_point, entity_data):
        # "on" → 1, "off" → 0

    def validate(self, value):
        # only accept 0 or 1
```

Existing standalone helper methods (`turn_on_lights()`, `turn_off_lights()`, `change_brightness()`, `change_thermostat_mode()`, `set_thermostat_temperature()`, `set_input_boolean()`) are relocated into their respective handler classes. Their internal logic stays identical; they simply move to an isolated home.

---

### **Domain Dispatch**

The dispatch architecture works like this following chart:

```python
_set_point()
  ↓
determine domain
  ↓
retrieve handler from self.handlers
  ↓
handler.validate()
  ↓
handler.set_point()
  ↓
_call_service()
```

One dictionary maps each HA domain to its handler:

```python
HANDLERS = {
    'light':         LightHandler,
    'climate':       ClimateHandler,
    'input_boolean': InputBooleanHandler,
    'lock':          LockHandler,
    'switch':        SwitchHandler,
}
```

---

### **Refactored `_set_point()`**

```
def _set_point(self, point_name, value):
    register = self.get_register_by_name(point_name)

    if register.read_only:
        raise IOError(
            "Trying to write to a point configured read only: " + point_name
        )

    # Convert value to expected type
    typed_value = register.reg_type(value)

    # Determine domain (e.g., "lock.front_door" → "lock")
    domain = register.entity_id.split('.', 1)[0]

    handler_class = HANDLERS.get(domain)

    if handler_class is None:
        raise ValueError(f"Unsupported device type: {domain}")

    handler = handler_class(
        self.ip_address,
        self.port,
        self.access_token
    )

    # Delegate validation and write logic to handler
    handler.set_point(
        register.entity_id,
        register.entity_point,
        typed_value
    )

    # Update cached value only after successful write
    register.value = typed_value

    return typed_value

if register.read_only:
    raise IOError(
        "Trying to write to a point configured read only: " + point_name
    )

# Convert value to expected type
typed_value = register.reg_type(value)

# Determine domain (e.g., "lock.front_door" → "lock")
domain = register.entity_id.split('.', 1)[0]

handler_class = HANDLERS.get(domain)

if handler_class is None:
    raise ValueError(f"Unsupported device type: {domain}")

handler = handler_class(
    self.ip_address,
    self.port,
    self.access_token
)

# Delegate validation and write logic to handler
handler.set_point(
    register.entity_id,
    register.entity_point,
    typed_value
)

# Update cached value only after successful write
register.value = typed_value

return typed_value
```

---

### **Refactored `_scrape_all()`**

```
def _scrape_all(self):
	result = {}
	read_registers = self.get_registers_by_type("byte", True)
	write_registers = self.get_registers_by_type("byte", False)
	
	for register in read_registers + write_registers:
	    try:
	        entity_data = self.get_entity_data(register.entity_id)
	
	        domain = register.entity_id.split('.', 1)[0]
	
	        handler_class = HANDLERS.get(domain)
	
	        if handler_class is None:
	            # Fallback behavior: return raw HA state
	            result[register.point_name] = entity_data.get("state", None)
	            continue
	
	        handler = handler_class(
	            self.ip_address,
	            self.port,
	            self.access_token
	        )
	
	        result[register.point_name] = handler.scrape(
	            register.entity_id,
	            register.entity_point,
	            entity_data
	        )
	
	    except Exception as e:
	        _log.error(
	            f"Error scraping entity {register.entity_id}: {e}"
	        )
	
	return result
```

Both methods are now clean dispatchers that never need to change when new device types are added.

---

### **Unified Service Call**

All handlers use a shared helper function to call HA services:

```python
_call_service(domain, service, entity_id, data=None)
```

This function:

- Automatically injects `"entity_id"` into the request payload
    - The function ensures the payload always includes {"entity_id": entity_id}, and if additional service data is provided, it is merged into the payload.
- Sends a POST request to:

```
/api/services/<domain>/<service>
```

- Raises an exception if the request fails or returns a non-2xx status code
- Logs the operation for auditing and debugging

Example:

```python
_call_service("switch","turn_on","switch.kitchen_light")
_call_service("lock","lock","lock.front_door")
```

---

## **Switch Domain Support**

**Supported entity format:** `switch.<object_id>`

**Read mapping (HA state → VOLTTRON value):**

| **HA State** | **VOLTTRON Value** |
| --- | --- |
| `"on"` | `1` |
| `"off"` | `0` |

**Write mapping (VOLTTRON value → HA service):**

| **VOLTTRON Value** | **HA Service Call** |
| --- | --- |
| `1` | `POST /api/services/switch/turn_on` with `{"entity_id": "switch.<object_id>"}` |
| `0` | `POST /api/services/switch/turn_off` with `{"entity_id": "switch.<object_id>"}` |

## **Lock Domain Support**

**Supported entity format:** `lock.<object_id>`

**Read mapping (HA state → VOLTTRON value):**

| **HA State** | **VOLTTRON Value** |
| --- | --- |
| `"locked"` | `1` |
| `"unlocked"` | `0` |
| `"jammed"` | Error or special state |
| `"unavailable"` | Error or special state |

**Write mapping (VOLTTRON value → HA service):**

| **VOLTTRON Value** | **HA Service Call** |
| --- | --- |
| `1` | `POST /api/services/lock/lock` with `{"entity_id": "lock.<object_id>"}` |
| `0` | `POST /api/services/lock/unlock` with `{"entity_id": "lock.<object_id>"}` |

For safety, unlock operations may optionally be restricted via configuration.

---

## **Registry Integration**

The existing registry structure is preserved:

| **Field** | **Description** |
| --- | --- |
| Volttron Point Name | User-facing name in VOLTTRON |
| Entity ID | HA entity identifier |
| Entity Point | State or attribute to read/write |
| Writable | TRUE or FALSE |
| Type | Data type |
| Units | Unit of measurement |

**Example switch entry:**

```python
Volttron Point Name: kitchen_switch
Entity ID: switch.kitchen_light
Entity Point: state
Writable: TRUE
```

**Example lock entry:**

```python
Volttron Point Name: front_door_lock
Entity ID: lock.front_door
Entity Point: state
Writable: TRUE
```

---

## **Alternatives Considered**

### **Alternative 1: Extend Existing if/elif Chain**

Add new elif blocks directly to `_set_point()` and `_scrape_all()` for locks and switches without refactoring.

**Pros:** Lowest effort, minimal risk of breaking existing functionality.

**Cons:** Continues to grow the elif chain without addressing OCP and SRP violations. Every future device type requires the same risky edit. Since the handler refactor is the intended long-term solution, implementing elif first means doing the same work twice.

**Decision:** Rejected. The handler architecture is implemented directly in this sprint to avoid redundant work and to establish the correct architecture from the start.

### **Alternative 2: Fully Registry-Driven Service Mapping**

All service mappings defined entirely in registry configuration, with no handler code.

**Pros:** Maximum flexibility — new domains require no driver code changes.

**Cons:** High configuration complexity, higher risk of misconfiguration, harder to validate and test.

**Decision:** Rejected in favor of the handler approach. However, optional registry-based overrides may be considered as a future enhancement (see Future Enhancements).

---

## **Risks and Tradeoffs**

### **1. Effort**

The handler architecture requires more initial effort than simply extending the elif chain. Specifically, it requires rewriting both `_set_point()` and `_scrape_all()`, relocating all existing helper methods into their respective handler classes, and re-running the full integration test suite to verify that no existing functionality is broken.

### **2. Risk of Breaking Existing Code**

Relocating existing light and climate logic into handler classes carries a risk of introducing regressions. Thorough integration testing is required to ensure backward compatibility.

### **3. Security Considerations**

**a. API Token Protection** The HAD requires an access token to communicate with HA via REST API. This token has full control over all connected devices. The token should be stored in VOLTTRON's config store rather than hardcoded in source code, and only authorized agents should be allowed to access it.

**b. Access Control for Sensitive Devices** Locks are high-sensitivity devices where unauthorized unlock operations could create physical security threats. Additional permission checks may be implemented in future by integrating with VOLTTRON authentication and authorization mechanisms. Handler-level validation ensures only valid operations are executed, while agent-level authorization enforcement is a future enhancement. For example, only specific VOLTTRON agents should be allowed to write to lock entities, or a secondary confirmation could be required before executing lock/unlock commands.

**c. Input Validation** Each handler must validate the type and range of input values before executing any operation. For example, `LockHandler` should only accept values {0, 1}, where:

- 1 represents the locked state
- 0 represents the unlocked state

Any other value must raise a validation error and must not be forwarded to Home Assistant.

**d. Logging and Auditing** For sensitive devices like locks, every write operation should be logged with: timestamp, the agent that initiated the operation, the target device, the action performed, and the result (success or failure).

**e. Error Handling and State Consistency** If a REST API call fails (e.g., network disconnection or HA not responding), the system should explicitly report the error rather than leaving the device in an uncertain state. This is especially critical for locks — users must always know whether the lock is currently locked or unlocked.

**f. Network Security** Communication between VOLTTRON and HA via REST API should use HTTPS encryption to prevent tokens and commands from being intercepted or tampered with.

---

## **Other Design Considerations**

### **Testability**

The handler pattern isolates each device type's logic in its own class. This allows unit tests to target a single handler without affecting other device code. For example, testing `LockHandler` does not require dealing with `LightHandler` logic.

### **Maintainability**

When each device type has its own handler class, new developers can quickly locate the relevant code. Fixing bugs or adding features only requires modifying one handler class, instead of searching through a long if/elif chain.

### **Backward Compatibility**

Existing light and thermostat configurations do not need to be modified. The handler pattern only refactors internal logic — the external interface (`_set_point()`, `_scrape_all()`) remains unchanged, so existing configurations and VOLTTRON agents continue to work without any changes.

---

## **Error Handling**

The driver will:

- Reject writes to read-only registers
- Reject unsupported entity domains with a clear error message
- Reject invalid values via handler-level validation
- Raise exceptions on HA API failure
- Log all control operations, with detailed logging for sensitive devices (locks)

---

## **PBI-3 Design Considerations (Daily Routines for Automated Home Control)**

PBI-3 is a scheduling automation feature that allows users to create daily routines to automatically control multiple devices at specified times (e.g., turn on lights at 6:30 AM, or lock doors and turn off lights at 10:00 PM).

This feature depends on the completion of PBI-1 (Lock) and PBI-2 (Switch), as routines need to be able to control these devices.

The handler architecture supports PBI-3 well for the following reasons:

**1. Unified Interface** Each handler has a consistent `set_point()` method. When a routine executes, it can call different devices in the same way without needing different logic for each device type.

**2. Easy to Extend** If routines need to support more device types in the future, only a new handler needs to be added without modifying the core routine logic.

**3. Error Handling** PBI-3 requires that a single device failure should not affect other actions. The handler pattern makes each device operation independent, allowing errors to be caught and logged individually.

---

## **Future Enhancements**

- **Registry-based service override:** Allow users to specify custom HA service mappings in the registry configuration, enabling support for new domains without driver code changes. This would complement the handler architecture by providing flexibility for non-standard or custom device types.
- **Additional domain handlers:** Extend support to `fan`, `cover`, `number`, and other HA domains as needed.
- **WebSocket-based control:** Replace or supplement REST API communication with HA's WebSocket API for real-time state updates and faster control.

---

## **Open Questions**

- How should special HA states such as `"jammed"` and `"unavailable"` be represented in VOLTTRON?
- Should unlock operations be restricted by default for safety?
- Should rate limiting or write debouncing be implemented in the driver?
- Should value normalization use numeric or string representations?