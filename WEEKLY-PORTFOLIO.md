# Weekly learning portfolio

## Week 1 — Event-driven foundations
The lecturer's available practical guide covers six activities: identifying event components, modelling an event queue, comparing procedural and event-driven code, debugging handlers, designing a system and self-assessment.

### Event component map
| System | Source | Event | Listener/receiver | Handler |
|---|---|---|---|---|
| ATM | Keypad | PIN key pressed | Input listener | Validate PIN |
| Lift | Floor button | Floor selected | Controller | Queue floor |
| Email app | Inbox control | Message selected | UI listener | Display message |
| Phone | Touchscreen | Call accepted | Call-state listener | Connect call |
| Traffic lights | Vehicle sensor | Vehicle detected | Signal controller | Adjust phase |
| Online shop | Cart button | Click | Action listener | Update cart |
| Thermostat | Temperature sensor | Threshold crossed | Rule listener | Switch heating |
| School portal | Login form | Submit | Form handler | Authenticate |

An event queue stores pending events. The event loop removes and dispatches them. A slow handler delays other events and can make an interface appear frozen. A procedural calculator follows a fixed sequence of prompts; an event-driven calculator waits for user actions. Their arithmetic may be identical while the control flow differs.

### Debugging
- Missing listener: register it on the correct event source.
- Long operation in Swing handler: move it off the Event Dispatch Thread.
- Swing controls updated from worker thread: publish changes on the EDT.
- Unvalidated input: validate and handle exceptions.

### Self-assessment
- [ ] Define event, source, listener and handler.
- [ ] Explain event queue and event loop.
- [ ] Compare procedural and event-driven flow.
- [ ] Explain why blocking a UI thread is harmful.

## Week 2 — Observer pattern
A subject maintains observers and notifies them when its state changes. This supports one-to-many updates without tightly coupling the subject to every display or component. Consider observer registration, removal and notification order.

## Week 3 — Swing foundations
A JFrame is a top-level window; panels group controls; layout managers arrange components. Build a form with labels, text fields and a submit button. Create Swing interfaces on the Event Dispatch Thread and provide validation feedback.

## Week 4 — Swing event handling
Attach ActionListener instances to buttons. A calculator can respond to digit, operator, equals and clear actions. Keep handlers short and handle invalid input and division by zero.

## Week 5 — Advanced Swing
Extend the form with menus, dialogs, tables and confirmation prompts. Use shared methods when multiple controls perform the same operation. Sample table data must be clearly identified as fictional.

## Week 6 — JavaFX foundations
A JavaFX application extends Application. A Stage represents a window, a Scene contains the scene graph and layout panes arrange controls. JavaFX needs a compatible SDK or build configuration.

## Week 7 — JavaFX events
JavaFX controls expose event properties such as setOnAction. Identify the source, event and handler. Delegate complex operations to services rather than placing all logic inside the handler.

## Week 8 — Properties and bindings
Observable properties notify interested components about changes. Bindings derive one value from another and reduce manual synchronisation. Consider when one-way or bidirectional binding is appropriate.

## Week 9 — Asynchronous programming
Slow work should not block the JavaFX Application Thread. JavaFX Task performs work in the background and provides success/failure handlers. UI updates must use framework-supported UI-thread mechanisms.

## Week 10 — Integrated capstone
Combine event-driven forms, validation, application services and a relational database. The capstone design is in CAPSTONE.md. It is a design and SQL exercise, not a claim of a deployed production system.

## Architecture pattern
```mermaid
flowchart TD
 A[User action] --> B[Event source]
 B --> C[Listener]
 C --> D[Handler and validation]
 D --> E[Application service]
 E --> F[Repository / database]
 F --> G[Result]
 G --> H[UI feedback]
```
