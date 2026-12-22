# IT Support Portfolio

When I pick up a computer, I want to know what failed, what I can test and how I’ll know it’s ready to go back into service. I put these cases together so you can follow the decisions I made and see what I left for the next technician.

## Desktop and field support

- **[Startup error and a missing network boot option](#a-laptop-that-showed-a-startup-error)**. I reset the BIOS settings, reimaged Windows over PXE and restarted the laptop four times. The error didn’t return, so I cleared it for reuse.
- **[A laptop that shut down when unplugged](#a-laptop-that-shut-down-when-unplugged)**. The battery stayed at 0% and the USB-C ports still failed after I reinstalled Windows and the drivers. I documented the results for a repair estimate. Management decided to retire the laptop.
- **[A site that couldn’t process payments](case-studies/anonymized-network-connectivity-incident.md)**. I helped staff trace the cables and find an extra router. After we corrected the connections, staff confirmed payments worked on both workstations.

[Read the case notes](#case-studies) · [Troubleshooting guides](#guides) · [Ticket escalation and handoff](processes/service-desk-ticket-lifecycle-and-escalation.md)

## Training, Windows and network investigations

These are my personal projects. Each one gave me a way to practice a skill I use in support.

- **[GunZ Aim and Movement Guide](https://github.com/hypnatiq/gunz-aim-and-movement-guide)**. I wrote step-by-step lessons and made 14 videos to help new and veteran players test how Hall Effect keyboard settings affect where they stop and aim while moving. [Open the guide](https://gunz-guide.netlify.app/).
- **[HypNO](https://github.com/hypnatiq/hypnatiq-network-observatory)**. I built a Windows tool to check which application opened a connection and compare what Windows reported with a packet capture. [Explore HypNO](https://hyp-no.netlify.app/).
- **[Enterprise Home Network Virtual Lab](https://github.com/hypnatiq/enterprise-home-network-virtual-lab)**. When a DNS lookup failed in my Hyper-V lab, I checked the return route and firewall rules. I verified that approved requests worked and restricted networks stayed blocked.
- **[AstrasGunZ network traffic analysis](https://github.com/hypnatiq/network-traffic-analysis-case-study)**. I compared three Wireshark captures and filtered 120,656 records from the longest capture by time, port, protocol and destination. The packets showed where traffic went. I still needed Windows process details to identify the application.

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

## Other projects

- [AI-Assisted Technical Project Workflow](https://github.com/hypnatiq/ai-assisted-technical-project-workflow) shows how I check AI-assisted work against my own test results.
- [HypBot Discord Server Builder](https://github.com/hypnatiq/hypbot-discord-server-builder) shows how I plan, check and undo changes to a Discord server.
- [Hypnatiq DPI Calibrator](https://github.com/hypnatiq/hypnatiq-dpi-calibrator) shows how I test mouse settings on Windows and restore the original settings.
- [Project Handoff Verification Toolkit](https://github.com/hypnatiq/project-handoff-verification-toolkit) contains the PowerShell scripts I use to check that files arrived intact and identify what changed.

[View all my public repositories](https://github.com/hypnatiq?tab=repositories)

## Author

Hanzley Philippeaux  
GitHub identity: Hypnatiq

Copyright 2026 Hanzley Philippeaux. See [LICENSE.md](LICENSE.md) and [SECURITY.md](SECURITY.md).
