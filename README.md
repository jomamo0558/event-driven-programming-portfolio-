# Event-Driven Programming Portfolio

A browsable, source-controlled portfolio covering the course progression from event-driven programming fundamentals through Java Observer, Swing, JavaFX, concurrency and the University Management System capstone.

**Portfolio website:** open [`index.html`](index.html) on GitHub (or enable GitHub Pages for a hosted landing page).

## Technology stack
- Java (core language and event notification patterns)
- Java Swing (desktop GUI and Event Dispatch Thread)
- JavaFX (event routing, FXML, properties, bindings, Task and Service)
- MySQL and JDBC (capstone persistence layer)
- HTML, CSS and JavaScript (portfolio presentation)

## Course progression
| Week | Topic |
|---:|---|
| 01 | Foundations of Event-Driven Programming |
| 02 | Observer Pattern |
| 03 | Building GUI Applications with Swing |
| 04 | Making Swing Applications Interactive |
| 05 | Advanced Swing Components |
| 06 | Introduction to Modern JavaFX |
| 07 | Event Handling in JavaFX |
| 08 | JavaFX Properties and Bindings |
| 09 | Asynchronous Programming in JavaFX |
| 10 | University Management System Capstone |

## Repository structure
- `weekly-work/` — week-by-week learning records, activity headings and evidence folders.
- `starter-examples/` — compact, original Java/Swing demonstrations.
- `projects/week10-university-management-system/` — capstone specification, SQL, source project and verification plan.
- `docs/` — setup, course map and activity register.
- `index.html`, `assets/` — portfolio landing page.

## Run the Java examples
Compile and run a standalone example from the repository root:

```bash
mkdir -p out
javac -d out starter-examples/week02-observer/WeatherStationDemo.java
java -cp out WeatherStationDemo
```

For Swing, use a desktop JDK. For JavaFX, use the Maven project and a compatible JavaFX runtime. For the capstone, configure a local MySQL database using the supplied SQL script and environment variables; do not commit database passwords.

## Academic integrity and verification
This portfolio is an original, structured implementation based on the supplied lecturer materials. The two student repositories were treated as navigation/organisation references only; their code and written work have not been copied. Code authored here is not evidence that it has been run on the student's computer. Add screenshots, observed outputs, test results and personal reflections after reviewing and executing each activity. Never submit fabricated execution evidence.

## Authoring and submission
Repository owner: `jomamo0558` (intended GitHub account). Suggested repository name: `event-driven-programming-portfolio`. Make the repository public if the lecturer needs to open the link without signing in.
