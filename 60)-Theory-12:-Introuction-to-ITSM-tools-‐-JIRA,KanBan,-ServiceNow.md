## How ITSM Tools Are Used in Daily Work of a Cloud Infrastructure Engineer
In real enterprise environments, a Cloud Infrastructure Engineer or Administrator handles most work through ITSM ticketing systems rather than ad-hoc requests. Tools like Jira (by Atlassian) and ServiceNow (by ServiceNow) organize and track all operational tasks.

Below is how these tools are used in daily operations.

Daily Work Flow of a Cloud Engineer

* Most daily tasks come as tickets or tasks assigned through the ITSM tool.

Typical daily flow:

* Login → Check assigned tickets → Work on tasks → Update status → Close tickets

### Common Daily Ticket Types
1) Incident Tickets (Something Broken): Used when services are down or degraded.

Examples:

* VM not reachable

* Application outage

* Network connectivity issue

* VPN failure

* Load balancer not responding

### Engineer actions:

* Troubleshoot issue

* Fix network or compute problem

* Restore service

* Update ticket with resolution

2) Service Requests: Requests for new infrastructure or changes.

Examples:

* Create new VM

* Increase disk size

* Create subnet

* Provide access to server

* Create load balancer

* Add firewall rule

* Engineer actions:

* Deploy resources

* Validate access

* Confirm request completion

3) Change Requests: Used when modifying production infrastructure.

Examples:

* Network migration

* Firewall rule updates

* Patch updates

* Server upgrades

* DNS changes

### Engineer actions

* Review approved change

* Implement during maintenance window

* Validate post-change

* Update ticket

4) Monitoring Alerts Converted to Tickets: Monitoring tools automatically generate tickets.

Examples:

* High CPU usage

* Storage almost full

* Instance stopped

* Network latency

* Engineer actions:

* Investigate alerts

* Fix resource issue

* Prevent recurrence

## How Kanban Boards Help Daily Work

Most ITSM tools use Kanban-style boards to show ticket progress.

Typical board:

* New → Assigned → In Progress → Waiting → Resolved → Closed


Engineers move tickets as work progresses.

This helps teams:

* Track workload

* Avoid overload

* Monitor SLA timelines

* Identify delays

Example: Daily Work of a Cloud Engineer

A normal day may include:

> Morning:

* Check overnight alerts

* Fix VM outage ticket

> Midday:

* Create subnet for Dev team

* Increase database storage

> Afternoon:

* Participate in production change window

* Update firewall rules

> End of day:

* Close resolved tickets

* Update documentation

### Why ITSM Is Important for Cloud Teams

ITSM tools ensure:

* Work is tracked

* SLA commitments are met

* No unauthorized changes occur

* Audit trails exist

* Teams coordinate properly

Without ITSM, operations become chaotic.