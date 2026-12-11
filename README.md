<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket – Ticket Lifecycle: Intake Through Resolution</h1>

This lab follows tickets through their full lifecycle in osTicket, from a user submitting a request to an agent resolving it, using realistic help desk scenarios.

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)
- osTicket

<h2>Operating Systems Used</h2>

- Windows 10 (21H2)

<h2>Ticket Lifecycle Stages</h2>

- Intake
- Assignment and Communication
- Working the Issue
- Resolution

<h2>Lifecycle Stages</h2>

**1. Intake**
A user submits a ticket through the end-user portal (`/osTicket/`), choosing a help topic that describes the problem. Example tickets:
- *Entire mobile/online banking system is down* — affects the whole company
- *Accounting department needs Adobe upgrade* — affects one department
- *CFO's laptop will no longer turn on* — affects one person

**2. Assignment and Communication**
An agent reviews each new ticket in the Agent panel and sets:
- **Priority and SLA** based on business impact (a company-wide outage gets Sev-A; a single-user issue gets a lower severity)
- **Department and team**, then assigns the ticket to the right agent or escalates it

The agent replies to the user to confirm the ticket was received and explain the next steps.

**3. Working the Issue**
The assigned agent troubleshoots the problem, adds internal notes to document what was tried, and updates the user as work progresses. Tickets that can't be solved at this level are escalated to the appropriate team.

**4. Resolution**
Once the issue is fixed, the agent documents the solution in the ticket, confirms with the user, and closes the ticket as **Resolved**. Closed tickets become a record that helps with similar issues later.

<h2>Related Labs</h2>

- [osTicket: Prerequisites and Installation](https://github.com/TeldrickM/osticket-prereqs)
- [osTicket: Post-Installation Configuration](https://github.com/TeldrickM/Post-Installation-Configuration)
