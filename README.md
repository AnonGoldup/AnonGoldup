# Nicholas Goldup

Aligning strategy and execution your business can depend on.

Systems administrator, DevOps engineer, database administrator and developer in Edmonton, Alberta. I run IT for a group of companies with offices and field crews across Edmonton and British Columbia: the networks, the Microsoft 365 tenants, the servers and the internal applications they rely on every day. Alongside that I take consulting and contract work. You deal with the person who designs the system, builds it, deploys it, and gets the call when it breaks.

I like the unglamorous half of IT. Backups that have been restored, not just taken. Scheduled jobs with a line saying what they do and why they exist. One login per person. A written answer to "what stops if this goes down". Most of the outages I have cleaned up came from skipping one of those, not from the technology.

---

## Written up

- **[Hard problems](https://nickgold.tv/hard-problems/)**: four production incidents from a 150-user business platform, written the way a vendor should write them up. A dashboard broken for everyone by six small misconfigurations. Intermittent origin errors hiding in default settings (98.18 percent uptime to 99.95 percent). A connection pool poisoned by its own health check. A Monday-morning job doing 1,400 queries where 205 would do.
- **[Before you sign](https://nickgold.tv/before-you-sign/)**: the questions to ask about any software, vendor or integration before a business commits. Whose credentials it runs on, which system owns the record, what the SLA actually covers, what it costs to turn off.

## Public repositories

- **[sql-server-maintenance](https://github.com/AnonGoldup/sql-server-maintenance)**: T-SQL for index maintenance, backup verification, health checks, capacity monitoring and performance analysis. Written against production databases, not sample ones.
- **[database-runbooks](https://github.com/AnonGoldup/database-runbooks)**: step-by-step runbooks for backup and recovery, incident response, patching and performance troubleshooting. Written for the person on call at 2 a.m. who did not build the system.
- **[SwitchTools](https://github.com/AnonGoldup/SwitchTools)**: Canadian Electrical Code calculators for pipe fill, voltage drop and transformers. Python and PyQt6, builds to a single Windows executable for people who will never install Python.

## Private work (ask)

- **Construction ERP and project management platform**: time entry, multi-level approvals, payroll export to Sage 300 CRE, Accubid estimate and Bluebeam drawing integration, a 13-module project hub, labour earned-value tracking, manpower planning, safety compliance sync and HR, for about 150 daily users. React, TypeScript, Node.js, SQL Server, Redis, BullMQ, Socket.IO, PM2, Nginx, Cloudflare, Prometheus, Grafana, GitHub Actions. Designed, built and operated solo; it replaced $60,000 a year in vendor licensing.
- **powershell-scripts**: the operational tooling behind a multi-company Microsoft 365 and SQL Server estate serving 150+ office staff and 400+ field staff. Backup verification that checks every recent backup and flags any database that has gone too long without one. Index maintenance that does only the work the data needs and mails a summary of what it touched. A health check on database state, disk headroom, performance and job status, scheduled to run before a user notices. Plus the Microsoft 365, onboarding and device scripts that carry the daily load. Everything writes a log of what it did and where.
- **onboarding-automation**: joiner, mover and leaver automation across Active Directory and Microsoft 365, in PowerShell, Power Automate and Microsoft Graph. One role template per department sets groups, licence, Teams, SharePoint and home folder, so every hire gets identical access without anyone remembering the list. Single hires or a whole intake from the HR spreadsheet, with a preview before anything is created. Offboarding disables the account, forwards mail, archives the home folder and schedules expiry. Automated tests verify every account after it is created, so a wrong template fails in the test, not on someone's first day. Four hours per hire down to one.
- **asset-inventory-sync**: asset inventory, kept honest. One register for everything with a serial number or a job attached to it: laptops, phones and workstations, but also vehicles, tools, materials and site equipment. The IT side is reconciled against what Intune and Active Directory actually see, through Microsoft Graph and Power Automate, so the device list matches the machines really out there. Hardware, OS and encryption details flow in automatically. Devices that stop checking in are flagged and optionally retired, machines enrolled in one system and missing from another are surfaced, and compliance and patch status ride along with each record. The non-IT assets come in through automated flows, so one system answers "where is it, who has it, and when did we last see it" for a truck as well as a laptop. CSV for the auditors, a self-contained HTML dashboard for everyone else.
- **infrastructure-lab**: the environment I break things in before they reach anything that matters, documented like production. Docker hosts running 30+ services, TrueNAS SCALE on ZFS with snapshots and replication, FortiGate firewall with VLAN segmentation (trusted, guest, IoT), Traefik with OAuth forward-auth and Cloudflare in front, WireGuard VPN, Prometheus, Grafana and Alertmanager with alert rules for the failures that actually happen (instance down, disk filling, container restart loops), Ansible playbooks for base hardening and Docker hosts, and backup scripts with retention. It is where the uptime fixes in Hard problems were rehearsed first.

---

## How I work

- **Name the problem class first.** People, process, policy or technology. Only the last one is fixed by buying or building software, and it is the least common of the four.
- **Software multiplies what is already there.** A broken process gets faster, not better. Fix the process, then automate it.
- **Requirements are nouns and numbers.** "Faster" and "more intuitive" are not a spec. How long does it take now, how long should it take, which steps, which systems, who owns the record.
- **Find the spreadsheet and the person.** The real system of record is usually a file on someone's desktop and the one colleague who knows the macro. Document it, then remove the single point of failure.
- **Access is not permission, and "it worked" is not testing.** No shared accounts, no production as the test environment, no secrets in repositories.
- **Read the paper before the demo.** What is one unit of pricing, what does the SLA cover, what is the remedy, what is the exit clause and the export format.
- **Documentation is a deliverable, not a courtesy.** If it lives only in my head, the job is not finished.
- **Done means tested end to end.** A green status, a go-live date and "on time, on budget" prove nothing until real work has gone through the system and come out the other side.

---

## Stack

| Area | What I actually run |
|---|---|
| Databases | SQL Server, PostgreSQL, T-SQL, stored procedures, query tuning, backup and recovery |
| Infrastructure | Windows Server, Active Directory, Linux, Hyper-V, Docker, TrueNAS, ZFS |
| Networking | VLANs, WireGuard, Fortinet, Traefik and Nginx, DNS and DHCP, Cloudflare |
| Cloud and identity | Microsoft 365, Entra ID, Intune, SharePoint, Azure |
| DevOps | GitHub Actions, PM2 clusters, rolling zero-downtime releases, Prometheus, Grafana, Pino, Artillery |
| Scripting | PowerShell, Python, Bash, T-SQL, Power Automate, C# and Microsoft Graph |
| Development | React, TypeScript, Vite, Tailwind, Node.js, Express, Socket.IO, REST APIs, Playwright, Vitest |
| Security | MFA, RBAC, firewall policy, audit logging, encryption, PIPEDA-aligned access controls |

---

Consulting: [nickgold.tv](https://nickgold.tv)
Email: nickgoldup.it@gmail.com
