<p align="center">
  <img src="./github-profile-hero.svg?v=c3b329da" alt="Hanzley Philippeaux GitHub introduction with the Hypnatiq eye-vortex logo" width="100%">
</p>


I support Windows endpoints across 29 clinical offices. I use Microsoft Intune and PXE imaging to deploy workstations and troubleshoot access issues in Active Directory, Microsoft Entra ID and Microsoft 365.

At CubeSmart, I supported a network of more than 1,500 locations. When a whole site went offline, I compared what I could see in Cisco Meraki with what people on site could trace back to a switch. If we needed a technician, I used those findings to guide the next round of testing.

I’ve documented more than 2,000 tickets, written over 30 knowledge base articles and trained new technicians. [See how I work through a site outage and a Windows deployment](https://github.com/hypnatiq/it-support-documentation-portfolio#how-i-approach-two-common-support-problems).

## How I troubleshoot and train others

When I train a technician, I ask them to show me where they got stuck. We walk through what still works, change one thing and check the original problem again. Then I have them repeat the steps on their own and explain what told them the fix worked.

## Featured projects

### [Hypnatiq Network Observatory](https://github.com/hypnatiq/hypnatiq-network-observatory)

I built HypNO to answer a question I had when reviewing network traffic on Windows. Which application opened this connection, and what do I know about it before I decide whether to block it?

HypNO brings together live TCP and UDP activity, packet captures and available process and publisher details. I keep what I observed on the PC separate from outside reputation reports. Once the user decides, HypNO can apply a reversible Windows Firewall rule and record the change.

### [GunZ Aim and Movement Guide](https://github.com/hypnatiq/gunz-aim-and-movement-guide)

I built [this community guide](https://gunz-guide.netlify.app/) around a problem I had in GunZ. I could land my first shot after a turn and lose the player on the second. Was I losing track of them when I moved or when I switched weapons?

I turned that question into a drill. The [community guide](https://gunz-guide.netlify.app/) includes 14 videos. Players follow a moving target while standing still, then add one action at a time. I show them what to watch for, how to repeat the test and when to go back to a previous setting.

### [Enterprise Home Network Virtual Lab](https://github.com/hypnatiq/enterprise-home-network-virtual-lab)

I built an isolated Hyper-V lab to test my home network design before buying hardware. I use Windows Server for identity, DNS and Group Policy, OPNsense to separate networks and FreeRADIUS to test certificate-based access. One [failed DNS test](https://github.com/hypnatiq/enterprise-home-network-virtual-lab#what-failed-and-what-i-learned) taught me to check how the reply gets back to the client.

### [AstrasGunZ Network Traffic Analysis Case Study](https://github.com/hypnatiq/network-traffic-analysis-case-study)

I created this case study to understand what traffic left my Windows PC while I used the AstrasGZ client. I captured and reviewed three controlled sessions, imported 120,656 packet records into a local Flask and SQLite viewer, and filtered the evidence by protocol, port, destination, and time.

The case study records what the capture showed, what it could not confirm, and what I would test next.

### [IT Support Documentation Portfolio](https://github.com/hypnatiq/it-support-documentation-portfolio)

I built this portfolio to show how I troubleshoot and document support work so another technician can continue without starting over. It includes sanitized runbooks, a service-desk process standard, and an anonymized network-connectivity case study built around the same method I use: confirm what is affected, record a baseline, change one condition, validate the original issue, and escalate with useful evidence.

## How I use AI

I use AI to help research a problem, plan tests and draft documentation. I check the results against my own captures, logs and test runs before I publish them.

## Other public work

- [AI-Assisted Technical Project Workflow](https://github.com/hypnatiq/ai-assisted-technical-project-workflow) documents the evidence and approval process I use across projects.
- [HypBot Discord Server Builder](https://github.com/hypnatiq/hypbot-discord-server-builder) explains how I stage, verify, and recover Discord server changes while keeping live credentials, IDs, member data, and private source out of the public repository.
- [Hypnatiq DPI Calibrator](https://github.com/hypnatiq/hypnatiq-dpi-calibrator) documents my Windows calibration method, Raw Input checks, settings recovery, repeated testing, and the limits of a personal recommendation.
- [Project Handoff Verification Toolkit](https://github.com/hypnatiq/project-handoff-verification-toolkit) contains the PowerShell scripts I use to create SHA-256 manifests, verify transferred folders, and compare returned project trees.

[View all my public repositories](https://github.com/hypnatiq?tab=repositories)
