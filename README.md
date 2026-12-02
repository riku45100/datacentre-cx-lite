# Datacentre CX Lite v0.6.0

A standalone, offline-first commissioning workspace packaged as a single HTML application.

## Run
1. Extract the ZIP archive.
2. Open `index.html` in a modern browser.
3. Data is stored locally in that browser using localStorage.

No server, installation, external libraries, or internet connection is required.

## Included modules
- Project overview and project management (from the supplied v0.2.0 baseline)
- Building Structure (building → block → floor → room)
- Equipment register with system, location, manufacturer, status, tags and notes
- Commissioning Checklists (new in v0.4.0)
  - L1 starter template
  - Editable templates with source and revision metadata
  - Checklist assignment to project and physical location
  - Optional equipment link when a compatible `dcx-equipment` register exists in local storage
  - Pass, Fail, N/A and Not Tested responses
  - Comments and evidence references
  - Completion progress, review, approval, rejection and reopening
  - JSON backup and restore
- Testing register for procedures, dates, equipment, results, responsible people, witnesses and notes
- Issues and Actions register for ownership, priority, due date, status, description and closure notes
- Evidence Library
  - Project-scoped evidence register for photos, documents, test sheets and certificates
  - Optional checklist links, file/URL/document references, notes, search and type filtering
  - Evidence records included in JSON backup and restore
- Reports with live counts by status/result and project-level JSON or CSV export
- Overview metrics and recent activity derived from the selected project's saved records

## Checklist content note
The included L1 checks are illustrative Datacentre CX starter content, not a representation of an official standard or project-approved procedure. Review and adapt them against the applicable contract documents, manufacturer instructions, specifications and approved commissioning procedures.

## Data and backup
Use **Data & Settings → Export JSON backup** to save projects, locations, equipment, tests, issues, checklist templates, checklist instances and evidence records. Import a compatible backup from the same screen. The Reports page can also export the selected project's records as JSON or CSV.

The app uses browser-local storage. It can be hosted as static files, but each browser/device keeps its own data. Clearing browser data or moving to another browser/device does not automatically transfer records; use backups.

## Limitations
- No user accounts, authentication, server synchronisation or multi-user collaboration.
- No shared database yet; database-backed storage can be considered after the static workflow is reviewed.
- Review names and approvals are recorded as workflow data, not cryptographic or legally verified signatures.
- Evidence records store references and metadata only. Files are not uploaded or embedded in the local database.
- L1 is enabled for checklist templates. L2–L5 are reserved for later development.
