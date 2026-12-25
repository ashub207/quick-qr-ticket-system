# Quick QR Ticket System

Product / software error ticketing system built with **Microsoft Power Apps**, **Power Automate**, and **SharePoint**. When a user faces an error or issue in a product/software, they scan the QR code and raise a ticket to get it resolved — the ticket is automatically prioritised and assigned to the right support team.

## Features
- QR-code entry to a Power Apps canvas app (Home, Success, Backend screens)
- Raise a ticket for any product/software error: category, location, description and photo/screenshot capture
- **Backend dashboard:** support team sees every ticket, its priority (emergency / high / medium / low) and assigned team
- **Ticket tracking:** status moves Open → In Progress → Resolved / Completed, so users can know whether their issue is resolved, still in progress, or completed
- Complaints stored in SharePoint list `QuickQRComplaints`
- **Power Automate flow "Quick QR - Assign Priority and Team"** sets Priority and AssignedTeam automatically and emails the team
- **Help Desk Inbox UI:** teams, views, ticket list, conversation, details/links, customer reports, side conversations
- **Chatbot for users:** Quick QR Assistant answers login/crash/payment/slow/track questions and raises tickets
- **Support workflow:** Welcome → Press 1 Support / Press 2 Sales → route, emergency escalation, ask details, resolve (Power Automate)
- Web demo with blue / lime / orange / red design, SVG icons

## Architecture
```
QR Code ─► Power Apps Canvas App ─► SharePoint: QuickQRComplaints
                                          │
                                          ▼
                          Power Automate: Assign Priority and Team
                                          │
                                          ▼
                                  Email to assigned team
```

## Live links
- Web demo: https://ashub207.github.io/quick-qr-complaint-system/
- Power Apps: https://apps.powerapps.com/play/e/default-1cdf34f3-08f9-43eb-9d4f-2ba4a1d20a6f/a/ee42eb4c-8e41-4906-8fac-34cec59346d7?tenantId=1cdf34f3-08f9-43eb-9d4f-2ba4a1d20a6f

## Setup
1. Create SharePoint list from `sharepoint/list-schema.md`.
2. Build/import the canvas app using `power-apps/app-build-guide.md` and `power-apps/formulas.md`.
3. Create the flow from `power-automate/assign-priority-team-flow.md`.
4. Generate a QR code pointing to the app play link and place it at complaint points.

## Known limitation
Photo capture works in the app; saving the photo to SharePoint is the next enhancement.

## Author
Ashish Baratam — Power Automation Developer | Data Analyst
Portfolio: https://ashub207.github.io

## Licence
MIT — see [LICENSE](LICENSE).
