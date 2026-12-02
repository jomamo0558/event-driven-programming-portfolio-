# Evidence and verification

## Evidence types
- **Source evidence:** code, SQL and diagrams present in this repository.
- **Expected output:** what should happen when a program runs.
- **Observed output:** what was actually seen during execution.
- **Runtime capture:** a screenshot or log captured from the real program with environment details.

Do not present expected output as observed output. Do not create terminal screenshots that imply a program ran when it did not. Sample database records are fictional.

## Verification register
| Component | Check | Status |
|---|---|---|
| Event queue model | Compile and run console program | Source included; runtime not recorded |
| Procedural calculator | Test valid operation and divide by zero | Source included; runtime not recorded |
| Observer demo | Register, notify and unregister observers | Source included; runtime not recorded |
| Swing demo | Launch and click button on desktop | Source included; runtime not recorded |
| JavaFX demo | Build with compatible JavaFX SDK | Source included; runtime not recorded |
| SQL schema | Execute schema and test uniqueness | Script included; DB execution not recorded |
| Capstone | Add/list/reject duplicate records | Design and SQL included; integrated app not claimed |

When testing, record date, OS, Java version, command, actual result and screenshot/log filename. Suggested screenshots: Week 1 queue console, Swing button demo, JavaFX event demo and SQLite query results. Add only captures from genuine execution.

## Course-material note
The available lecturer documents cover Week 1 practical work and calculator form-building options. The later-week sequence is informed by the supplied example portfolio and standard topic progression; no unseen lecturer handouts are represented as reviewed.
