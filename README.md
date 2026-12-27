# IT Support Portfolio

When I pick up a laptop, I want to know what failed and how I’ll know it’s ready to go back into service. These are the checks I ran, the decisions we made and the notes I left for the next technician.

[Desktop and endpoint support](#desktop-and-endpoint-support) · [Network troubleshooting](#network-troubleshooting) · [Technical documentation and training](#technical-documentation-and-training)

## Desktop and endpoint support

### Case studies

- **[Restored Start and Search after a firewall change](https://github.com/hypnatiq/windows-11-workstation-hardening#start-and-search-troubleshooting).** During my Windows 11 workstation rebuild and firewall hardening project, I compared the failure with saved ESET screenshots, identified the outbound IPv6 loopback rule I had changed, restored access to `::1`, restarted Search and repeated the original test successfully.
- [Two keys failed before Windows loaded](#two-keys-failed-before-windows-loaded). The issue continued after a fresh installation. We sent the laptop to the manufacturer, who reported physical damage.
- [A laptop came in labeled for network imaging](#a-laptop-came-in-labeled-for-network-imaging). A teammate found a disabled computer account. I verified that I could sign in after it was re-enabled.
- [The touchpad missed some clicks](#the-touchpad-missed-some-clicks). I could reproduce the issue by changing where I pressed.
- [A laptop showed a startup error](#a-laptop-that-showed-a-startup-error). I reset the BIOS settings, reimaged Windows over PXE and restarted the laptop four times before clearing it for reuse.
- [A laptop shut down when unplugged](#a-laptop-that-shut-down-when-unplugged). I documented the charging and USB-C issues for a repair estimate. Management chose to retire it.

#### Two keys failed before Windows loaded

The T and Y keys weren’t responding. I wanted to know if the same thing happened before Windows loaded, so I tried both keys at the network boot (PXE) screen. Neither one worked there either.

The Windows installation finished successfully. I tried the same two keys again and they still didn’t work. At that point, I could reproduce the problem outside Windows and on a fresh installation.

We sent the laptop to the manufacturer for inspection. The manufacturer reported physical damage.

#### A laptop came in labeled for network imaging

The note on the laptop said it needed to boot from the network. A teammate checked Active Directory and found that the computer account was disabled.

Once the account was re-enabled, I signed in with my domain credentials and started a Group Policy refresh. I recorded the successful sign-in and marked the laptop ready to return to the office.

#### The touchpad missed some clicks

The user reported that both touchpad buttons had stopped working. When I tried them, some clicks registered and others didn’t. I tried the corners and then the center of each button.

| What I tested | What happened |
| --- | --- |
| Pressed the outside corners | The clicks registered consistently. |
| Pressed closer to the center | Some clicks didn’t register. |
| Tapped with one finger | I could select an item. |
| Tapped with two fingers | The right-click menu opened. |

If I’d only pressed the outside corners, I would’ve missed the issue. I documented where the clicks failed so another technician could repeat the test.

#### A laptop that showed a startup error

One laptop showed an error during startup, even in Safe Mode. When I tried to reimage it, the network boot option was missing. I reset the BIOS settings and checked the boot options again. Once I could start the laptop over the network, I reimaged Windows using PXE.

Since the original problem happened at startup, I restarted the laptop four times. The error didn’t come back during those checks, so I marked it ready for redeployment.

I had changed both the BIOS settings and the Windows installation. I could confirm the laptop passed the startup check, but I couldn’t tell which change cleared the original error.

#### A laptop that shut down when unplugged

A second laptop shut down as soon as I unplugged it, even after two hours on the charger. I reinstalled Windows from a USB drive and installed the manufacturer’s drivers. The USB-A ports worked. The USB-C ports still didn’t work, and the battery stayed at 0% after more than 45 minutes on the charger.

I documented those results and followed up on a repair estimate. Management declined the repair because of the cost and chose to retire the laptop. I could show which functions still failed, but the tests didn’t tell me which component had failed.

### Field note from a laptop that had been in storage

On a separate laptop that had been in storage, I checked Active Directory and confirmed the computer was still joined to the domain, but its account was disabled. I re-enabled the account, moved it back to the organizational unit for unassigned devices, refreshed Group Policy and marked it ready for dispatch.

### Preparing a Windows workstation for a clinical office

A workstation can start Windows and still be unusable for the person it was assigned to. I separate deployment from the checks that tell me someone can actually work.

I use PXE imaging, domain joins and Microsoft Intune during endpoint deployment. If a user cannot get started, I narrow it down to the step that failed. Can the device reach the network? Can the user sign in? Does the expected configuration apply? Can they open the application they need?

That sequence helps me distinguish a device configuration issue from an access issue. I document the failed step, the change and the result of repeating that step so the next technician knows where to pick up.

## Network troubleshooting

### A site couldn’t process payments

I worked with staff remotely to trace the cables and locate an extra router. After we moved the connections to the switch, staff confirmed that payments worked on both workstations. [Read the incident notes](case-studies/anonymized-network-connectivity-incident.md).

### When a whole site loses connectivity

A caller tells me the network is down. I first ask whether anyone can still get online and whether the phones and payment terminals are affected too. That helps me decide whether to start with one device or a shared connection.

I compare what I can see in the network dashboard with what someone on site can physically trace. I ask them to follow the cable from the affected device and identify the switch port at the other end. If the connection passes through another device, I check where both cables go. A loop and a disconnected cable need different fixes.

After a correction, I ask the user to repeat the task that failed. If we need a field technician, I pass along the affected devices, ports, checks already completed and the next physical test. I use those notes to guide the technician through the rest of the investigation.

### Personal projects and lab work

- **[AstrasGunZ network traffic analysis](https://github.com/hypnatiq/network-traffic-analysis-case-study)**. I compared three Wireshark captures and filtered 120,656 records from the longest capture by time, port, protocol and destination. The packets showed where traffic went. I still needed Windows process details to identify the application.
- **[HypNO](https://github.com/hypnatiq/hypnatiq-network-observatory)**. I built a Windows tool to check which application opened a connection and compare what Windows reported with a packet capture. [Explore HypNO](https://hyp-no.netlify.app/).
- **[Enterprise Home Network Virtual Lab](https://github.com/hypnatiq/enterprise-home-network-virtual-lab)**. When a DNS lookup failed in my Hyper-V lab, I checked the return route and firewall rules. I verified that approved requests worked and restricted networks stayed blocked.

## Technical documentation and training

I write support notes so the next technician can pick up where I left off without asking the user to start over.

### Guides

- [Windows Printer Troubleshooting](guides/windows-printer-troubleshooting.md)
- [Enterprise VPN Troubleshooting](guides/enterprise-vpn-troubleshooting.md)
- [Network Camera and Recording-System Troubleshooting](guides/network-camera-recording-system-troubleshooting.md)

### Escalation and handoff

- [Service Desk Ticket Lifecycle and Escalation Standard](processes/service-desk-ticket-lifecycle-and-escalation.md)

### What I leave for the next technician

- What failed and how did I reproduce it?
- What still worked under the same conditions?
- What changed between tests?
- What happened when I repeated the original task?
- Was the device ready for use? If it needed more work, who was handling it?

### Teaching someone to test one change at a time

I created the [GunZ Aim and Movement Guide](https://github.com/hypnatiq/gunz-aim-and-movement-guide) for new and veteran players learning to use Hall Effect keyboards. I could land shots while standing still or walking, but when I dashed, my crosshair sometimes stopped short of the target or went past it.

I tested one keyboard setting at a time and turned my notes into written drills and 14 videos. Players can [follow the guide](https://gunz-guide.netlify.app/) and [test when a key registers and resets](https://gunz-guide.netlify.app/rapid-trigger-cycle-tester.html) before trying the change in a match.

### How I work through a ticket

1. Confirm the affected users, systems, and business impact.
2. Write down what still works before making changes.
3. Start with the least disruptive useful check.
4. Change one condition at a time when possible. Record any changes made together.
5. Record the result after each change.
6. Escalate with evidence when the work reaches my access, authority, or responsibility limits.
7. Ask the user to repeat the original task and confirm the result.
8. Record how to reverse the change, who has the next step and when to follow up.

## About these examples

- I wrote these examples for my portfolio and kept the original employer documents private.
- I removed identifying details from the support cases and simplified the payment incident. The workstation and site connectivity walkthroughs describe how I handle recurring issues.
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
