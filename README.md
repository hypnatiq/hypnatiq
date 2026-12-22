<p align="center">
  <img src="./github-profile-hero.svg?v=c3b329da" alt="Hanzley Philippeaux GitHub introduction with the Hypnatiq eye-vortex logo" width="100%">
</p>

I’ve spent more than three years in desktop and endpoint support. My team supports 29 cardiology offices. I visit sites to upgrade Windows workstations, troubleshoot laptops and help staff with EKG machines and fax lines.

At CubeSmart, I averaged more than 25 tickets a day and 92% weekly SLA compliance. When an entire site went offline, I worked with staff and field technicians to trace the connections and decide what to test next.

**Where to start**

- [HypNO](https://github.com/hypnatiq/hypnatiq-network-observatory) shows how I trace a Windows network connection back to an application.
- [GunZ Aim and Movement Guide](https://github.com/hypnatiq/gunz-aim-and-movement-guide) shows how I teach players to check whether keyboard timing affects their aim while moving.
- [My Hyper-V lab](https://github.com/hypnatiq/enterprise-home-network-virtual-lab) shows what I checked when a DNS request failed.
- [Traffic analysis](https://github.com/hypnatiq/network-traffic-analysis-case-study) shows what I learned from three Wireshark captures.
- [Two laptop case studies](https://github.com/hypnatiq/it-support-documentation-portfolio#case-studies) show why I cleared one laptop for reuse and followed up on a repair estimate for the other.

## How I support users

I use PXE and Microsoft Intune to deploy workstations. I troubleshoot sign-in and access issues in Active Directory, Microsoft Entra ID and Microsoft 365.

I also manage the disposal of retired IT equipment. I reorganized the storage area and standardized the disposal procedures on schedule, then reported the results to IT leadership.

At CubeSmart, I was part of the remote IT support team for a company with 1,500+ locations. When a site went offline, I compared what I could see in Cisco Meraki Dashboard with what staff could trace back to a switch port. If we needed a field technician, I walked them through what I’d already checked and used their findings to decide what to test next.

Each of my 20 to 25 daily calls generated a ticket. Freshservice also assigned tickets through a round-robin system. I documented 2,000+ support tickets, wrote 30+ knowledge base articles and trained fellow technicians.

## How I prioritize requests and train others

As an operations manager in logistics, I led three supervisors and 50+ employees across shifts. I trained employees, adjusted staffing based on incoming volume and oversaw daily dispatch for 45+ drivers. When deliveries fell behind, I had to decide where the team was needed most.

I use the same approach in IT. If a site can’t process payments and another employee can work from a different computer, I start with the payment issue.

When I train a fellow technician, I ask them to show me where they got stuck. We check what still works, change one thing and repeat the task that failed. Then I ask them to explain what the result tells them and what they’d check next.

[See how I troubleshoot a site outage and a Windows deployment](https://github.com/hypnatiq/it-support-documentation-portfolio#how-i-approach-two-common-support-problems).

## Featured projects

### [Hypnatiq Network Observatory](https://github.com/hypnatiq/hypnatiq-network-observatory)

I built [HypNO](https://hyp-no.netlify.app/) because I wanted to know which application opened an unfamiliar network connection on my Windows PC. I compare TCP connections and UDP endpoints with packet captures and check the process, service and publisher details Windows can provide.

HypNO shows what happened on the PC separately from what outside reputation services report. The user can review a connection, apply a Windows Firewall rule and undo that change later.

### [GunZ Aim and Movement Guide](https://github.com/hypnatiq/gunz-aim-and-movement-guide)

I wrote [this community guide](https://gunz-guide.netlify.app/) for new and veteran GunZ players learning to use Hall Effect keyboards. A player can aim accurately while standing still and miss once they start moving. If a key registers or resets earlier or later than expected, it can change where the player stops and where the crosshair lines up when they fire.

I tested one setting at a time and turned my notes into step-by-step lessons and 14 videos. Players compare standing aim, walking and dashing, check key timing with the [Rapid Trigger Cycle Tester](https://gunz-guide.netlify.app/rapid-trigger-cycle-tester.html) and repeat the test in full matches.

### [Enterprise Home Network Virtual Lab](https://github.com/hypnatiq/enterprise-home-network-virtual-lab)

I built an isolated Hyper-V lab to test my home network design before buying hardware. I use Windows Server for identity, DNS and Group Policy, OPNsense to separate networks and FreeRADIUS to test certificate-based access. One [failed DNS test](https://github.com/hypnatiq/enterprise-home-network-virtual-lab#what-failed-and-what-i-learned) taught me to check how the reply gets back to the client.

### [AstrasGunZ Network Traffic Analysis Case Study](https://github.com/hypnatiq/network-traffic-analysis-case-study)

I used Wireshark to review three sessions with the AstrasGZ game client on my Windows PC. I imported 120,656 packet records from the longest capture into a local Flask and SQLite viewer. I filtered the records by protocol, port, destination and time.

I could see where the traffic went. To identify which application opened a connection, I still needed to match it to a process on the PC. That question helped shape HypNO.

### [IT Support Documentation Portfolio](https://github.com/hypnatiq/it-support-documentation-portfolio)

I write my notes so the next technician can pick up where I left off. I included two laptop cases, guides for printers, VPNs and network cameras, and an example of how I helped staff trace cables, find an extra router and verify payments on two workstations.

## How I use AI

I use AI to help research a problem, plan tests and draft documentation. I check the results against my own captures, logs and test runs before I publish them.

## Other public work

- [AI-Assisted Technical Project Workflow](https://github.com/hypnatiq/ai-assisted-technical-project-workflow) shows how I check AI-assisted work against my own test results.
- [HypBot Discord Server Builder](https://github.com/hypnatiq/hypbot-discord-server-builder) shows how I plan, check and undo changes to a Discord server.
- [Hypnatiq DPI Calibrator](https://github.com/hypnatiq/hypnatiq-dpi-calibrator) shows how I test mouse settings on Windows and restore the original settings.
- [Project Handoff Verification Toolkit](https://github.com/hypnatiq/project-handoff-verification-toolkit) contains the PowerShell scripts I use to check that files arrived intact and identify what changed.

[View all my public repositories](https://github.com/hypnatiq?tab=repositories)
