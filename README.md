# Datacentre CX Lite v0.4.0

A standalone, offline-first commissioning workspace packaged as a single HTML application.

## Run
1. Extract the ZIP archive.
2. Open `index.html` in a modern browser.
3. Data is stored locally in that browser using localStorage.

No server, installation, external libraries, or internet connection is required.

## Included modules
- Project overview and project management (from the supplied v0.2.0 baseline)
- Building Structure (building → block → floor → room)
- Commissioning Checklists (new in v0.4.0)
  - L1 starter template
  - Editable templates with source and revision metadata
  - Checklist assignment to project and physical location
  - Optional equipment link when a compatible `dcx-equipment` register exists in local storage
  - Pass, Fail, N/A and Not Tested responses
  - Comments and evidence references
  - Completion progress, review, approval, rejection and reopening
  - JSON backup and restore

## Checklist content note
The included L1 checks are illustrative Datacentre CX starter content, not a representation of an official standard or project-approved procedure. Review and adapt them against the applicable contract documents, manufacturer instructions, specifications and approved commissioning procedures.

## Data and backup
Use **Data & Settings → Export JSON backup** to save projects, locations, checklist templates and checklist instances. Import a compatible backup from the same screen.

The app uses browser-local storage. Clearing browser data or moving to another browser/device does not automatically transfer records; use backups.

## Limitations
- No user accounts, authentication, server synchronisation or multi-user collaboration.
- Review names and approvals are recorded as workflow data, not cryptographic or legally verified signatures.
- Evidence is currently captured as a reference/identifier; file uploads and evidence storage belong to a future Evidence module.
- L1 is enabled. L2–L5 are reserved for later development.