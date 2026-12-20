# IT Support Documentation Portfolio

Sanitized, vendor-neutral support documentation by Hanzley Philippeaux.

This portfolio shows how I approach technical support work: confirm who and what is affected, gather evidence, start with the safest useful check, change one condition at a time, validate the user's original issue, and escalate with clear notes when the work reaches my access or responsibility limits.

The documents were rebuilt from my own support-writing methods and incident notes. Employer, customer, employee, credential, account, device, network, ticket, and internal-system details were removed.

## How I approach two common support problems

These examples combine recurring tasks from my work. They leave out identifying details. The checks describe how I work, without assigning a single cause or outcome to every incident.

### When a whole site loses connectivity

A caller tells me the network is down. I first ask whether anyone can still get online and whether the phones and payment terminals are affected too. That helps me decide whether to start with one device or a shared connection.

I compare what I can see in the network dashboard with what someone on site can physically trace. I ask them to follow the cable from the affected device and identify the switch port at the other end. If the connection passes through another device, I check where both cables go. A loop and a disconnected cable need different fixes.

After a correction, I ask the user to repeat the task that failed. If we need a field technician, I pass along the affected devices, ports, checks already completed and the next physical test. I use those notes to guide the technician through the rest of the investigation.

### Preparing a Windows workstation for a clinical office

A workstation can start Windows and still be unusable for the person it was assigned to. I separate deployment from the checks that tell me someone can actually work.

I use PXE imaging, domain joins and Microsoft Intune during endpoint deployment. If a user cannot get started, I narrow it down to the step that failed. Can the device reach the network? Can the user sign in? Does the expected configuration apply? Can they open the application they need?

That sequence helps me distinguish a device configuration issue from an access issue. I document the failed step, the change and the result of repeating that step so the next technician knows where to pick up.

## Portfolio contents

### Guides

- [Windows Printer Troubleshooting](guides/windows-printer-troubleshooting.md)
- [Enterprise VPN Troubleshooting](guides/enterprise-vpn-troubleshooting.md)
- [Network Camera and Recording-System Troubleshooting](guides/network-camera-recording-system-troubleshooting.md)

### Process standards

- [Service Desk Ticket Lifecycle and Escalation Standard](processes/service-desk-ticket-lifecycle-and-escalation.md)

### Case studies

- [Anonymized Network Connectivity Incident](case-studies/anonymized-network-connectivity-incident.md)

## How I structure the work

1. Confirm the affected users, systems, and business impact.
2. Capture a safe baseline.
3. Start with the least disruptive useful check.
4. Change one condition at a time.
5. Record the result after each change.
6. Escalate with evidence when the work reaches my access, authority, or responsibility limits.
7. Validate the user's original workflow, not only an intermediate signal.
8. Document rollback, ownership, and follow-up.

## Experience boundary

- These are portfolio reconstructions, not copies of an employer knowledge base.
- The incident case study uses a real troubleshooting approach but is anonymized and simplified.
- Product names appear only when they are needed to cite public vendor documentation.
- Example addresses use documentation-only ranges when an address is necessary.
- Nothing in this portfolio authorizes bypassing access controls, changing security policy, or making an unapproved production change.

## Where to start

1. Read the anonymized connectivity incident to see the full troubleshooting path from observation through validation.
2. Open the guide closest to the issue you want to review.
3. Use the service-desk standard to see how I record ownership, escalation, rollback, and closure.

## Author

Hanzley Philippeaux  
GitHub identity: Hypnatiq

Copyright 2026 Hanzley Philippeaux. See [LICENSE.md](LICENSE.md) and [SECURITY.md](SECURITY.md).
