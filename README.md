# SafeAccess Edge — RFID Access Control & Library Inventory

A Cisco Packet Tracer IoT simulation that brings together RFID-controlled door access, a self-service library kiosk, and wireless shelf inventory. The project demonstrates how edge-device logic can make local decisions while publishing device state to a central IoT dashboard.

> **Project type:** Academic IoT / networking simulation  
> **Platform:** Cisco Packet Tracer 9.0  
> **Firmware runtime:** Packet Tracer IoT JavaScript API  
> **Status:** Simulation and educational prototype — not a production access-control system

## Contents

- [Project goals](#project-goals)
- [System architecture](#system-architecture)
- [Repository contents](#repository-contents)
- [Features](#features)
- [Requirements](#requirements)
- [Getting started](#getting-started)
- [Firmware configuration](#firmware-configuration)
- [Device state and telemetry](#device-state-and-telemetry)
- [Verification scenarios](#verification-scenarios)
- [Security and limitations](#security-and-limitations)
- [Future improvements](#future-improvements)
- [Project report](#project-report)

## Project goals

SafeAccess Edge explores a small, end-to-end IoT workflow in a simulated environment:

1. Read RFID tags near an edge device and make an access or circulation decision locally.
2. Drive simulated outputs such as a door actuator and LCD, and provide immediate feedback.
3. Track occupancy, loans, and shelf availability as device state.
4. Report state to a Packet Tracer IoT server for centralized monitoring.

The design is intentionally split across focused device scripts so that access control, circulation, and inventory logic can be inspected and changed independently.

## System architecture

```mermaid
flowchart LR
    Tags[RFID badges and book tags] --> Door[Door reader firmware]
    Tags --> Kiosk[Library kiosk firmware]
    Tags --> Shelf[Wireless inventory reader]
    Door --> Actuator[Door actuator and LCD]
    Kiosk --> KioskIO[LCD and kiosk status]
    Door -. IoE state reports .-> Server[Packet Tracer IoT server / dashboard]
    Kiosk -. IoE state reports .-> Server
    Shelf -. inventory and loan state .-> Server
    Kiosk -. loan bitmask .-> Shelf
```

The reader scripts discover nearby simulated devices with Packet Tracer's `devicesAt()` API and read each device's `CardID` property. They report state through `IoEClient`; the door and kiosk also update simulated outputs with `customWrite()`.

The project file contains the simulated topology and IoT devices. Firmware templates are provided separately under `code_firmware/` for inspection and manual use in Packet Tracer's device programming interface.

## Repository contents

```text
.
├── SafeAccess_Edge_RFID_Achraf_Hasnaoui.pkt  # Packet Tracer simulation
├── Compte_rendu_SafeAccess_Edge_RFID_Achraf_Hasnaoui.pdf  # Project report (French)
├── Readme_Help.txt                            # Original quick-start notes
└── code_firmware/
    ├── smart_reader.txt                       # Door access reader template
    ├── library_kiosk.txt                      # Library loan/return kiosk template
    └── library_inventory.txt                  # Wireless shelf inventory template
```

The firmware files use the `.txt` extension so they can be reviewed as source text in GitHub. They contain JavaScript intended for Packet Tracer's IoT device runtime; they are not a Node.js application and do not have a standalone package/build setup.

## Features

### RFID door access

`smart_reader.txt` implements a configurable door reader with:

- An in-firmware badge directory containing IDs, names, and roles, plus a blocked-badge list.
- Role-based authorization controlled by the `ALLOWED` configuration.
- Entry/exit tracking and an occupancy count maintained by the reader.
- Visitor access only while a non-visitor host is inside.
- A timed door-open command, LCD feedback, and reader status reporting.
- A lockout and alarm after three consecutive denied attempts; the lockout lasts 30 seconds.
- Normal, evacuation, and lockdown modes. Evacuation commands the simulated door open; lockdown restricts normal access to administrators.
- Remote dashboard inputs for door opening, alarm acknowledgement, and mode selection.

### Self-service library kiosk

`library_kiosk.txt` models circulation for four configured books and two configured students. It supports:

- Student sessions that expire after 60 seconds.
- Book checkout and return, with ownership checks.
- A maximum of three simultaneous loans per student.
- Duplicate/unknown tag feedback and an LCD-based interaction flow.
- A 40-second simulated startup period before the kiosk accepts transactions.

The catalog, student directory, and loan assignments are defined in the script and held in memory while the simulation runs.

### Wireless shelf inventory

`library_inventory.txt` scans for configured book tags in its coverage area and reports:

- Number of books detected on the shelf.
- Number of books missing that are not currently marked as loaned.
- Per-book shelf-presence flags.
- Loan state received from the kiosk as a compact bitmask.

The inventory reader sends updates when its state changes and periodically refreshes its report. Its scan range is configured independently from the door reader and kiosk.

## Requirements

- Cisco Packet Tracer **9.0** (the simulation is authored for this version).
- A desktop capable of running Packet Tracer and opening `.pkt` project files.
- No Node.js, npm, database, or external hardware is required for the supplied simulation.

Packet Tracer behavior can vary between releases. If an IoT device API or dashboard behavior differs in another version, use Packet Tracer 9.0 when reproducing the provided project.

## Getting started

1. Clone or download this repository.
2. Open `SafeAccess_Edge_RFID_Achraf_Hasnaoui.pkt` in Cisco Packet Tracer 9.0.
3. Start the simulation in **Realtime** mode and allow the topology and IoT devices to initialize.
4. Open the IoT server from the simulated administrator PC's web browser. The supplied topology uses `http://192.168.30.10`; use the account configured inside your local Packet Tracer project.
5. Inspect the IoT dashboard for reader, kiosk, and inventory state. Use the scenarios below to exercise the device interactions.

> The repository's helper notes include simulator login details. Do not copy simulator passwords into this README, commit them to source control, or reuse them outside the local Packet Tracer lab. If credentials have been exposed elsewhere, replace them in the simulation.

### Using the firmware templates

The `.txt` files are source templates, not automatic imports into the `.pkt` file. To edit or load one:

1. Open the corresponding IoT device in Packet Tracer and locate its programming/script editor.
2. Review the current device script and keep a backup before replacing it.
3. Copy the relevant template into the device's JavaScript editor.
4. Replace template tokens such as `__ZONE__`, `__ALLOWED__`, and `__DEBUG__` with values appropriate for that device. These tokens are build-time placeholders, not valid JavaScript values as written.
5. Match the script's output slots, device names, tag properties, and IoT state definitions to the topology. Save the project and run the simulation again.

Use the existing `.pkt` as the source of truth for device wiring and topology. The text files provide the logic for review/customization; they do not include an automated deployment or build step.

## Firmware configuration

Configuration is currently performed in each script rather than through an external settings file:

| Template | Main configuration | Runtime behavior |
| --- | --- | --- |
| `smart_reader.txt` | `ZONE`, `ALLOWED`, badge/role arrays, blocked badge list, output slots, timing and scan distance | Door access, occupancy, alarm, and operating mode |
| `library_kiosk.txt` | Book and student arrays, loan quota, session/startup timing, LCD slot, scan distance | Checkout/return and loan-state reporting |
| `library_inventory.txt` | Book catalog, scan dimensions, LCD slot, `DEBUG` placeholder | Shelf presence, missing-book count, and loan-state synchronization |

When changing IDs or roles, update all related entries consistently. The inventory reader and kiosk must use matching book IDs and ordering because each position in the kiosk's loan bitmask corresponds to a book position in the inventory reader's catalog.

## Device state and telemetry

Device state is registered with `IoEClient.setup()` and published with `IoEClient.reportStates()` as comma-separated values. The field order is part of the firmware/dashboard integration; change both sides together if it is modified.

| Device | Reported state, in order |
| --- | --- |
| Door reader | Current card ID, status (`Valid`, `Invalid`, `Waiting`), occupancy, alarm, mode (`Normal`, `Evacuation`, `Lockdown`) |
| Library kiosk | Current card ID, status, total active loans, four per-book loan flags, loan bitmask, uptime in seconds |
| Inventory reader | Books on shelf, missing books, received loan bitmask, four per-book shelf-presence flags |

The kiosk encodes loan state as a four-bit integer: bit *n* corresponds to the book at index *n* in the catalog. The inventory reader receives that value and compares it with its own scan, so catalog ordering must remain identical in both scripts.

## Verification scenarios

Run these checks in **Realtime** mode using the RFID-tagged devices already present in the project:

1. **Authorized entry and exit:** present an authorized badge at a door reader. Confirm the door output opens, the LCD reports entry, and occupancy increases. Present it again and confirm exit is recorded and occupancy decreases.
2. **Denied access and lockout:** present an unknown or unauthorized badge. Confirm access is denied. After three consecutive failures, verify that the reader raises its alarm and enters a timed lockout.
3. **Operating modes:** use the IoT dashboard to change the door reader between normal, evacuation, and lockdown modes. Confirm the LCD, door command, and badge behavior match the selected mode.
4. **Library checkout:** wait for the kiosk startup countdown to finish, present a student card, then present an available book tag. Confirm checkout feedback and that the loan state is reflected in the dashboard/inventory reader.
5. **Library return and limits:** present the borrowing student's card and the same book to return it. Also verify that a book already assigned to another student cannot be checked out and that the per-student quota is enforced.
6. **Shelf inventory:** move a book tag into or out of the reader's scan area. Confirm the on-shelf and missing counts update, accounting for books currently marked as loaned.

These are manual simulation checks. The repository does not currently include an automated test harness or measured performance/accuracy results.

## Security and limitations

This project is an educational simulation, not a deployable physical access-control product. In particular:

- Badge identities, roles, blocked IDs, catalog entries, and student records are hard-coded in firmware. The scripts do not implement secure credential provisioning or cryptographic tag authentication.
- Door authorization, lockout state, occupancy, and loans are held in device memory; persistence across resets and authoritative server-side transactions are not implemented.
- The simulation's IoT dashboard and device communication are not presented as a hardened security boundary. Network segmentation, authenticated/authorized APIs, audit retention, and tamper resistance need a production design.
- The door output and RFID reads are simulated Packet Tracer behaviors. They do not establish the safety or reliability of real locks, readers, emergency egress, or physical wiring.
- The source templates contain configuration placeholders and depend on Packet Tracer-specific APIs.

Do not use the example firmware or topology to secure real facilities without a dedicated security, safety, and hardware engineering review.

## Future improvements

Potential next steps for evolving the prototype include:

- Move identities, roles, and book records out of firmware into a controlled provisioning workflow.
- Add persistent, server-authoritative records for access events, occupancy, and circulation.
- Define authenticated device-to-server communication and explicit authorization for remote door commands.
- Add repeatable test cases for invalid badges, lockout timing, visitor/host rules, mode transitions, loan conflicts, and inventory synchronization.
- Improve fault handling and observability for lost connectivity, stale state, and device restarts.
- Document the Packet Tracer topology, device-to-script mapping, and state schema alongside screenshots or a deployment diagram.

These are proposed improvements; they are not implemented or performance claims.

## Project report

The accompanying [project report (PDF)](Compte_rendu_SafeAccess_Edge_RFID_Achraf_Hasnaoui.pdf) provides the original project documentation. [Readme_Help.txt](Readme_Help.txt) contains brief local simulation notes.

## License

No license is currently specified in this repository. Unless the repository owner adds one, all rights remain with the respective copyright holder; do not assume the source or project assets are licensed for reuse.
