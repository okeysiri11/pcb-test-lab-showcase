# PCB Test Lab / Alarm Logger

**Creator:** Timofey Karpenchuk  
**Status:** Prototype · partial technical review

Laboratory diagnostics and event logging with a web interface for reviewing records and preparing reports.

## Technology
React · TypeScript · Vite · Vitest (verified in the lab frontend); other components not yet documented publicly.

## Product
A laboratory software project focused on recording diagnostic events, reviewing event history, and preparing reports through a web interface. The public case study covers the software-facing diagnostics workflow only.

## Scope
- Event logging and review.
- Web-based diagnostic interface.
- Reporting and record presentation.

## Conceptual software workflow
```mermaid
flowchart LR
  A[Diagnostic records] --> B[Event log]
  B --> C[Web interface]
  C --> D[Reports]
```

## Verified evidence
The laboratory frontend manifest lists React, React Router, TypeScript, Vite and Vitest. An associated Alarm Logger repository was located. The two original repositories are private; no original source files, hardware specifications, operational data or deployment details are published here.

## Status
Prototype / ongoing engineering work. A public runnable demonstration and screenshots have not been independently verified.

[Back to the complete engineering portfolio](https://github.com/okeysiri11/engineering-portfolio)
