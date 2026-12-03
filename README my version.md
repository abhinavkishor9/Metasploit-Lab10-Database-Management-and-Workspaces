# Metasploit-Lab10-Database-Management-and-Workspaces
## Overview
### 1. Introduction

Metasploit Framework is not just an exploitation framework. It also provides a database-backed environment for organizing reconnaissance findings, service information, vulnerabilities, credentials, and collected artifacts.

The database integration helps security analysts maintain assessment information across multiple testing activities without having to manually track every discovered host and service.

Metasploit commonly uses PostgreSQL as its database backend.

### 2. Role of PostgreSQL in Metasploit

PostgreSQL stores information generated during Metasploit operations.

Examples include:

- Discovered hosts.
- Open network services.
- Service banners and version information.
- Notes associated with assessment activities.
- Identified vulnerabilities.
- Collected credentials.
- Loot and other collected artifacts.

The database makes this information available through Metasploit console commands.

A working database connection is therefore important for maintaining persistent assessment records.

#### Important Commands

```text
db_status
```

Checks whether Metasploit is connected to its database.

```bash
msfdb start
```

Starts the Metasploit-managed database where supported by the installation.

### 3. Understanding Metasploit Workspaces

A workspace is a logical container used to separate assessment data.

For example, an analyst might maintain separate workspaces for:

- Network reconnaissance.
- Web application testing.
- Internal network assessments.
- Individual training labs.
- Different client environments.

This separation helps prevent findings from unrelated assessments from becoming mixed together.

#### Workspace Commands

```text
workspace
```

Lists available workspaces and identifies the current workspace.

```text
workspace -a Lab10-Database-Management
```

Creates and switches to a new workspace.

```text
workspace Lab10-Database-Management
```

Switches to an existing workspace.

```text
workspace -v
```

Displays workspace information and record counts.

The asterisk in the workspace listing identifies the currently selected workspace.

### 4. Nmap Integration with Metasploit

Nmap is a network discovery and service enumeration utility.

Metasploit supports integration with Nmap through the `db_nmap` command.

Unlike running a standalone Nmap command, `db_nmap` records the scan results in the active Metasploit workspace when database connectivity is available.

Example:

```text
db_nmap -sV -p 21,22,80,139,445,3306 192.168.174.129
```

#### Understanding the Options

| Option | Purpose |
|---|---|
| `db_nmap` | Runs Nmap through Metasploit |
| `-sV` | Attempts service and version detection |
| `-p` | Specifies the TCP ports to scan |
| IP address | Identifies the target |

This allows an analyst to populate the Metasploit database with discovered host and service information.

### 5. Inspecting Database Records

Metasploit provides several commands for reviewing information stored in the database.

| Command | Purpose |
|---|---|
| `hosts` | Displays discovered hosts |
| `services` | Displays discovered services |
| `notes` | Displays stored notes |
| `vulns` | Displays vulnerability records |
| `creds` | Displays credential records |
| `loot` | Displays collected artifacts |
| `workspace -v` | Displays workspace record counts |

These commands help analysts review the information accumulated during an assessment.

An important distinction is that an empty database category does not mean that the corresponding security issue does not exist. It means that no records are currently stored in that category within the selected workspace.

### 6. Exporting Metasploit Database Information

Metasploit supports exporting workspace data.

The XML export option allows an analyst to preserve workspace information in a structured format.

Example:

```text
db_export -f xml /tmp/Lab10-Database-Management.xml
```

The resulting file can be used for later review or import into another Metasploit environment.

Exported assessment data may contain sensitive information, particularly if credentials or collected artifacts are present. It should be stored and shared securely.

### 7. Practical Importance

Database management is an important part of structured security assessments.

Without organized records, analysts may lose track of:

- Which hosts have been discovered.
- Which services were identified.
- Which vulnerabilities were recorded.
- Which credentials were collected.
- Which artifacts belong to a particular assessment.

Workspaces provide separation, database commands provide visibility, and exports provide a way to preserve the assessment data.

### Conclusion

Metasploit database management combines PostgreSQL connectivity, workspace organization, reconnaissance integration, record inspection, and export functionality.

Understanding these capabilities helps analysts maintain structured and traceable assessment records rather than treating every scan as an isolated activity.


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

## Lab Objectives

### Primary Objective

Understand how Metasploit uses its PostgreSQL database and workspace functionality to organize, maintain, inspect, and export information collected during security assessments.

### Technical Objectives

1. Verify network connectivity between Ubuntu WSL and the Metasploitable 2 target.

2. Confirm that Nmap is installed and available in the Ubuntu environment.

3. Identify the initial Metasploit database connectivity issue.

4. Investigate the missing Ubuntu PostgreSQL service unit without making unnecessary system-level changes.

5. Restore Metasploit database connectivity using its database management mechanism.

6. Understand the difference between launching Metasploit and establishing a working database connection.

7. Review existing Metasploit workspaces.

8. Create and select a dedicated workspace for Lab 10.

9. Understand how workspace separation prevents assessment records from becoming mixed.

10. Execute a service-version detection scan using `db_nmap`.

11. Verify that discovered host and service information is stored in the active workspace.

12. Inspect the database categories for notes, vulnerabilities, credentials, and loot.

13. Review workspace statistics and understand the meaning of individual record counts.

14. Export the active workspace into XML format.

15. Verify the exported file from the Ubuntu terminal.

### Analytical Objectives

- Distinguish between a successful database connection and a successful framework launch.
- Understand how reconnaissance results become persistent database records.
- Interpret service-detection results without treating banners as independent proof of installed software versions.
- Distinguish an empty vulnerability table from a confirmed absence of vulnerabilities.
- Compare different scanner results and preserve discrepancies for further investigation.
- Understand the importance of maintaining assessment data securely.

### Expected Learning Outcome

By completing this lab, the learner should be able to manage Metasploit database connectivity, organize assessment information using workspaces, populate the database through Nmap integration, inspect stored records, and export workspace information for future reference.

## Lab Scenario

### Scenario: Establishing a Structured Reconnaissance Database

You are conducting a controlled security assessment of a Metasploitable 2 virtual machine in an isolated training environment.

During earlier exercises, you performed individual service enumeration activities against the target. Those exercises generated useful information about FTP, SSH, HTTP, SMB, and other exposed services.

However, collecting reconnaissance results through separate commands is only part of an assessment. A security analyst also needs a reliable way to organize findings, maintain assessment records, and preserve the information for later investigation.

For this exercise, you will use Metasploit's PostgreSQL database integration to establish a structured assessment workspace.

### Initial Challenge

When Metasploit was launched, the database status returned:

```text
[*] postgresql selected, no connection
```

An attempt to inspect the standard Ubuntu PostgreSQL service also showed that the service unit was unavailable.

Before proceeding with reconnaissance, you must investigate the database connectivity issue and restore the existing Metasploit database connection without deleting previously stored assessment information.

### Assessment Tasks

Once database connectivity is restored, review the existing workspaces and create a dedicated workspace named:

`Lab10-Database-Management`

Use this workspace to conduct a controlled Nmap service-detection scan against the authorized Metasploitable 2 target.

The scan should focus on six previously relevant TCP ports:

- 21 – FTP
- 22 – SSH
- 80 – HTTP
- 139 – NetBIOS-SSN
- 445 – SMB
- 3306 – MySQL

After the scan, inspect the information stored in the workspace.

Review the discovered host, service inventory, notes, vulnerabilities, credentials, and loot records. Compare the active workspace's record counts with the existing workspaces to understand how Metasploit maintains assessment separation.

Finally, export the dedicated workspace into XML format and verify that the exported file exists.

### Investigation Focus

The exercise is not intended to exploit the target or establish that it is vulnerable.

Instead, the focus is on building a reliable assessment-management workflow.

Pay particular attention to the difference between information that was successfully recorded, categories that contained no records, and observations that require further investigation.

The earlier MySQL scanner timeout should also be considered alongside the later Nmap result, which identified an open MySQL service. The difference between these observations should be preserved rather than explained through an unsupported assumption.

### Expected Outcome

At the end of the exercise, the analyst should have:

- A functioning Metasploit database connection.
- A dedicated workspace for the assessment.
- A recorded host and six discovered services.
- An inspected database inventory.
- Verified workspace statistics.
- An XML export of the assessment workspace.

The result is a structured and reproducible reconnaissance record that can support subsequent vulnerability assessment and investigation activities.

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

