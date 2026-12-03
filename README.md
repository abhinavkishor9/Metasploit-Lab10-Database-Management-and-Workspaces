# Lab 10 – Metasploit Database Management and Workspaces
## Overview

This lab explores how Metasploit Framework uses its PostgreSQL database to organize, store, retrieve, and export reconnaissance information.

The exercise focuses on database connectivity, workspace management, Nmap integration through `db_nmap`, and inspection of hosts, services, notes, vulnerabilities, credentials, and loot.

A dedicated workspace named `Lab10-Database-Management` was created to keep the lab's results separate from previously existing workspaces.

## Lab Environment

| Component | Details |
|---|---|
| Host OS | Windows 11 |
| Linux Environment | Ubuntu 24.04 WSL |
| Metasploit Framework | 6.5.12-dev- |
| Nmap | 7.94SVN |
| Database | PostgreSQL |
| Target | Metasploitable 2 |
| Target IP | 192.168.174.129 |
| Workspace | Lab10-Database-Management |

## Objectives

- Understand the role of PostgreSQL in Metasploit.
- Diagnose and restore Metasploit database connectivity.
- Understand how Metasploit workspaces isolate assessment data.
- Create and select a dedicated workspace.
- Integrate Nmap scanning with Metasploit using `db_nmap`.
- Inspect hosts and discovered services stored in the database.
- Review notes, vulnerabilities, credentials, and loot records.
- Understand workspace record counts using `workspace -v`.
- Export workspace information into XML format.

## Database Connectivity and Troubleshooting

Initially, Metasploit reported:

```text
[*] postgresql selected, no connection
```

The Ubuntu environment did not have a discoverable `postgresql.service` unit:

```text
Unit postgresql.service could not be found.
```

Running the Metasploit database startup command:

```bash
msfdb start
```

was followed by a successful database connection on the next Metasploit launch:

```text
[*] Connected to msf. Connection type: postgresql.
```

This confirmed that the Metasploit database was accessible, even though the standard Ubuntu PostgreSQL service command was unavailable.

## Workspace Management

The existing workspaces were:

- Metasploit-Labs
- default

A separate workspace was created:

```text
Lab10-Database-Management
```

Commands used:

```text
workspace
workspace -a Lab10-Database-Management
workspace Lab10-Database-Management
```

The active workspace was verified using:

```text
workspace
```

The asterisk identified `Lab10-Database-Management` as the current workspace.

## Nmap Integration

Nmap was available in Ubuntu WSL:

```text
Nmap version 7.94SVN
```

A connectivity check confirmed that the target was reachable:

```text
4 packets transmitted, 4 received, 0% packet loss
```

The following scan was executed from within Metasploit:

```text
db_nmap -sV -p 21,22,80,139,445,3306 192.168.174.129
```

The scan identified six open TCP services.

| Port | Service | Detected Version |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 |
| 80 | HTTP | Apache 2.2.8 (Ubuntu) DAV/2 |
| 139 | NetBIOS-SSN | Samba smbd 3.X - 4.X |
| 445 | NetBIOS-SSN | Samba smbd 3.X - 4.X |
| 3306 | MySQL | MySQL 5.0.51a-3ubuntu5 |

The scan also reported:

- Host is up.
- OS identification: Unix/Linux.
- SMB workgroup: WORKGROUP.

These are Nmap service-detection results and should not be interpreted as independent verification of installed software binaries.

## Database Inspection

The following Metasploit database commands were executed:

```text
hosts
services
notes
vulns
creds
loot
workspace -v
```

### Recorded Host

| Field | Result |
|---|---|
| Address | 192.168.174.129 |
| OS Name | Linux |
| Purpose | server |

### Recorded Services

Six services were stored in the active workspace.

| Port | Protocol | Service | State |
|---|---|---|---|
| 21 | TCP | FTP | Open |
| 22 | TCP | SSH | Open |
| 80 | TCP | HTTP | Open |
| 139 | TCP | NetBIOS-SSN | Open |
| 445 | TCP | NetBIOS-SSN | Open |
| 3306 | TCP | MySQL | Open |

### Other Database Records

| Record Type | Result |
|---|---|
| Notes | 0 |
| Vulnerabilities | 0 |
| Credentials | 0 |
| Loot | 0 |

No vulnerability, credential, or loot records were returned in this workspace. This does not establish that the target has no vulnerabilities or credentials; it only describes the records currently stored in this workspace.

## Workspace Statistics

The `workspace -v` command returned:

| Workspace | Hosts | Services | Vulnerabilities | Credentials | Loot | Notes |
|---|---:|---:|---:|---:|---:|---:|
| default | 1 | 6 | 1 | 0 | 0 | 7 |
| Metasploit-Labs | 1 | 27 | 2 | 0 | 0 | 3 |
| Lab10-Database-Management | 1 | 6 | 0 | 0 | 0 | 0 |

The results demonstrate that each workspace maintains its own assessment records.

## XML Export

The workspace was exported using:

```text
db_export -f xml /tmp/Lab10-Database-Management.xml
```

Metasploit confirmed:

```text
[*] Finished export of workspace Lab10-Database-Management to /tmp/Lab10-Database-Management.xml [ xml ]...
```

The exported file was verified:

```bash
ls -lh /tmp/Lab10-Database-Management.xml
```

Observed file:

```text
-rw-r--r-- 1 abhinav abhinav 11K Dec  3 06:43 /tmp/Lab10-Database-Management.xml
```

The XML export provides a portable representation of the workspace data.

## Key Learnings

1. Metasploit relies on a database backend to persist assessment information.
2. A database connection issue does not necessarily mean that the database installation is missing.
3. `msfdb start` can restore the Metasploit-managed database connection in this environment.
4. Workspaces help separate information from different labs and assessments.
5. `db_nmap` integrates Nmap scanning with Metasploit's database.
6. Database commands allow analysts to inspect stored hosts, services, notes, vulnerabilities, credentials, and loot.
7. An empty vulnerability or credential listing is not proof that the target is secure.
8. XML exports provide a way to preserve and transfer workspace information.

## Limitations and Observations

- The initial database connection was unavailable and required startup through `msfdb start`.
- The Ubuntu `postgresql.service` unit was not found.
- The Ruby gem ambiguity warnings appeared during startup but did not prevent Metasploit from operating.
- The lab scan covered six specified TCP ports, not every port on the target.
- No vulnerability assessment or exploitation was performed as part of this exercise.
- No credentials or loot were collected.

## Conclusion

Lab 10 demonstrated the importance of database-backed assessment management in Metasploit.

The database connection was restored, a dedicated workspace was established, and Nmap results were successfully recorded and inspected through Metasploit.

Finally, the workspace was exported into an XML file, completing the database management and reporting workflow.
