# IT Support Documentation Portfolio

I write support notes so another technician can pick up a ticket without asking the user to start over. These examples show how I tested equipment, worked with staff remotely and checked whether the original problem came back.

**[Start with the three case studies](#case-studies)**

- One laptop passed four restarts after I reset the BIOS settings and reimaged Windows.
- Another still wouldn’t charge after I reinstalled Windows and the manufacturer’s drivers. I documented the results for a repair estimate.
- At a site that couldn’t process payments, I helped staff trace cables and find an extra router. Staff confirmed payments worked on both workstations after we corrected the connections.

I recreated these examples from my own troubleshooting notes and removed identifying details about people, employers, devices and internal systems.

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
- [A laptop that showed a startup error](#a-laptop-that-showed-a-startup-error)
- [A laptop that shut down when unplugged](#a-laptop-that-shut-down-when-unplugged)

#### A laptop that showed a startup error

One laptop showed an error during startup, even in Safe Mode. When I tried to reimage it, the network boot option was missing. I reset the BIOS settings and checked the boot options again. Once I could start the laptop over the network, I reimaged Windows using PXE.

Since the original problem happened at startup, I restarted the laptop four times. The error didn’t come back during those checks, so I marked it ready for redeployment.

I had changed both the BIOS settings and the Windows installation. I could confirm the laptop passed the startup check, but I couldn’t tell which change cleared the original error.

#### A laptop that shut down when unplugged

A second laptop shut down as soon as I unplugged it, even after two hours on the charger. I reinstalled Windows from a USB drive and installed the manufacturer’s drivers. The USB-A ports worked. The USB-C ports still didn’t work, and the battery stayed at 0% after more than 45 minutes on the charger.

I documented those results and followed up on a repair estimate. Management declined the repair because of the cost and chose to retire the laptop. I could show which functions still failed, but the tests didn’t tell me which component had failed.

#### What I leave for the next technician

- What failed and how did I reproduce it?
- What still worked under the same conditions?
- What changed between tests?
- What happened when I repeated the original task?
- Was the device ready for use? If it needed more work, who was handling it?

## How I structure the work

1. Confirm the affected users, systems, and business impact.
2. Write down what still works before making changes.
3. Start with the least disruptive useful check.
4. Change one condition at a time.
5. Record the result after each change.
6. Escalate with evidence when the work reaches my access, authority, or responsibility limits.
7. Ask the user to repeat the original task and confirm the result.
8. Document rollback, ownership, and follow-up.

## Experience boundary

- I wrote these examples for my portfolio and kept the original employer documents private.
- The incident case study uses a real troubleshooting approach but is anonymized and simplified.
- I name tools I used, such as Microsoft Intune, and link to public vendor documentation where it helps explain a step.
- Example addresses use documentation-only ranges when an address is necessary.
- Nothing in this portfolio authorizes bypassing access controls, changing security policy, or making an unapproved production change.

## Where to start

1. Read the connectivity case to see how staff helped me trace cables and test payments on both workstations.
2. Open the guide closest to the issue you want to review.
3. Use the service-desk standard to see how I record ownership, escalation, rollback, and closure.

## Author

Hanzley Philippeaux  
GitHub identity: Hypnatiq

Copyright 2026 Hanzley Philippeaux. See [LICENSE.md](LICENSE.md) and [SECURITY.md](SECURITY.md).
