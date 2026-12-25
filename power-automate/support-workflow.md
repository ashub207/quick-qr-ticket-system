# Power Automate Support Workflow (Welcome → Support / Sales)
Like a call/chat IVR flow:
1. Trigger: When a user raises a ticket (Power Apps / chatbot / call) or SharePoint item created.
2. A. Welcome: "Thanks for contacting support. Press 1 / choose Talk to support, Press 2 / For sales inquiries."
3. A. Support branch: hold/route to support team → if emergency, set Priority=Emergency and escalate → ask error details/screenshot → create/update SharePoint ticket → notify assigned team → track Open → In Progress → Resolved/Completed → notify user.
4. B. Sales branch: hold/route to sales → ask requirement → create lead/ticket.
Power Apps screens: Help Desk Inbox (teams, views, ticket list, conversation, details/links panel), Chatbot screen (Quick QR Assistant with suggested questions), Backend dashboard (priority/emergency, status tracking).
Chatbot: answers login/password, app crash, payment, slow loading, ticket tracking; raises ticket when it cannot resolve.

## Full workflow (Power Apps + Power Automate)
1. User scans QR / opens chatbot / WhatsApp / email / call.
2. Welcome flow: Press 1 Support, Press 2 Sales.
3. Chatbot tries resolve (login, password, crash, payment, slow, sync); if not resolved, raises ticket.
4. Power Automate assigns Priority (Emergency/High/Medium/Low) + AssignedTeam by category/keywords, emails team, creates SharePoint item.
5. Backend Help Desk Inbox: teams/views/ticket list/conversation/details/links/customer reports/side conversations/actions (reply, note, macro, AI Copilot, knowledge).
6. Status tracking Open → In Progress → Resolved/Completed; user notified at each change.
