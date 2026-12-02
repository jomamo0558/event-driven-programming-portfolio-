# Event Driven Programming — Learning Portfolio

**Student:** John Calvin Omamo | **Admission:** 25ZAD110558  
**Institution:** Riara University | **Programme:** BSc. Computer Science  
**Unit:** Event Driven Programming (**RBCS7312**)

This portfolio organises practical learning from event-driven foundations to observers, Swing, JavaFX, asynchronous work and an integrated student-records capstone.

## Contents
- [Weekly learning guide](WEEKLY-PORTFOLIO.md)
- [Source examples](SOURCE-EXAMPLES.md)
- [Capstone and database](CAPSTONE.md)
- [Reflection drafts](REFLECTIONS.md)
- [Evidence and verification policy](EVIDENCE.md)

## Learning outcomes
Explain events, sources, listeners, handlers, queues and loops; compare procedural and event-driven programs; build interfaces that respond to events; use observers and properties; keep slow work off UI threads; and separate interface, business logic and persistence.

## Course alignment
The available lecturer materials cover Week 1 activities and calculator form-building options. The ten-week progression in this portfolio uses the supplied example repositories as structural references. Weeks 2–10 are a coherent study sequence, not a claim that unseen lecturer handouts were reviewed. Check later activities against any additional lecturer instructions.

## Requirements
Java 17+ (Java 21 recommended). Swing is included in the JDK. JavaFX requires a compatible JavaFX SDK or Maven setup. SQLite may be used for the sample schema.

## Running a console example
```bash
mkdir -p out
javac -d out src/EventQueueSimulation.java
java -cp out EventQueueSimulation
```
See the weekly guide for other examples. GUI applications require a desktop environment.

## Academic integrity
Sample database rows are fictional. Expected output is not proof of execution. Runtime screenshots should be captured from actual program execution and labelled with environment details. Reflection drafts must be personalised to describe work actually completed.
