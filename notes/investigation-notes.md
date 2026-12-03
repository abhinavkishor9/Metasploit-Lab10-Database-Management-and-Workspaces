
# Lab 10 – Investigation Notes

## Investigation Summary

This exercise focused on understanding how Metasploit stores and organizes reconnaissance information through its PostgreSQL database.

The investigation covered database connectivity, workspace creation, Nmap integration, service inventory, database record inspection, and XML export.

The target was the Metasploitable 2 virtual machine at `192.168.174.129`.

## 1. Initial Environment Validation

The target was tested from Ubuntu WSL using ICMP:

```bash
ping -c 4 192.168.174.129
```

Observed result:

```text
4 packets transmitted, 4 received, 0% packet loss
```

Nmap availability was verified:

```bash
nmap --version
```

Observed version:

```text
Nmap version 7.94SVN
```

This confirmed that the scanning utility was available and the target was reachable.

## 2. Database Connectivity Investigation

The initial Metasploit database status was:

```text
[*] postgresql selected, no connection
```

An attempt to inspect the standard PostgreSQL service returned:

```text
Unit postgresql.service could not be found.
```

Starting the service through Ubuntu's service command also failed because the unit was unavailable.

The following Metasploit database command was then executed:

```bash
msfdb start
```

After launching Metasploit again, database connectivity was confirmed:

```text
[*] Connected to msf. Connection type: postgresql.
```

### Finding

Metasploit successfully re-established its PostgreSQL database connection after `msfdb start`.

The exact reason why the database was initially disconnected was not established.

## 3. Workspace Investigation

Existing workspaces were reviewed:

```text
workspace
```

Observed workspaces:

- Metasploit-Labs
- default

A dedicated workspace was created:

```text
workspace -a Lab10-Database-Management
```

The workspace was selected and verified:

```text
workspace Lab10-Database-Management
workspace
```

The asterisk confirmed that `Lab10-Database-Management` was active.

### Finding

A separate workspace was successfully created without deleting or modifying the previously existing workspace records.

## 4. Nmap Service Detection

The following command was executed inside Metasploit:

```text
db_nmap -sV -p 21,22,80,139,445,3306 192.168.174.129
```

### Observed Results

| Port | Service | Detected Version |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 |
| 80 | HTTP | Apache 2.2.8 (Ubuntu) DAV/2 |
| 139 | NetBIOS-SSN | Samba smbd 3.X - 4.X |
| 445 | NetBIOS-SSN | Samba smbd 3.X - 4.X |
| 3306 | MySQL | MySQL 5.0.51a-3ubuntu5 |

Additional observations:

- Target host was up.
- Nmap identified Unix/Linux operating systems.
- SMB workgroup information was reported as WORKGROUP.

### Finding

Six specified TCP services were detected as open and their service information was recorded in Metasploit.

The `db_nmap` command successfully integrated the scan results with the active workspace.

## 5. Host and Service Database Inspection

The following commands were executed:

```text
hosts
services
```

The host record showed:

```text
192.168.174.129    Linux    server
```

The services table contained six records corresponding to the Nmap scan.

### Finding

The target host and all six discovered services were successfully stored in the active workspace.

## 6. Additional Database Record Inspection

The following commands were used:

```text
notes
vulns
creds
loot
```

Observed results:

| Database Category | Records |
|---|---:|
| Notes | 0 |
| Vulnerabilities | 0 |
| Credentials | 0 |
| Loot | 0 |

### Interpretation

No records were returned for these categories in the current workspace.

This is not evidence that the target has no vulnerabilities, credentials, or accessible files.

It simply means that these record categories were empty at the time of inspection.

## 7. Workspace Statistics

The command:

```text
workspace -v
```

returned the following record counts:

| Workspace | Hosts | Services | Vulns | Creds | Loots | Notes |
|---|---:|---:|---:|---:|---:|---:|
| default | 1 | 6 | 1 | 0 | 0 | 7 |
| Metasploit-Labs | 1 | 27 | 2 | 0 | 0 | 3 |
| Lab10-Database-Management | 1 | 6 | 0 | 0 | 0 | 0 |

### Finding

The active workspace contained one host and six services.

The previously existing workspaces retained their own independent record counts.

## 8. XML Export

The export command was executed:

```text
db_export -f xml /tmp/Lab10-Database-Management.xml
```

Metasploit reported that the export completed successfully.

The file was verified outside Metasploit:

```bash
ls -lh /tmp/Lab10-Database-Management.xml
```

Observed result:

```text
-rw-r--r-- 1 abhinav abhinav 11K Dec  3 06:43 /tmp/Lab10-Database-Management.xml
```

### Finding

The active workspace was successfully exported into an XML file of approximately 11 KB.

## 9. Important Cross-Lab Observation

During the earlier MySQL version detection exercise, the Metasploit module:

```text
auxiliary/scanner/mysql/mysql_version
```

returned a connection timeout on TCP port 3306.

During this lab, Nmap's service detection identified:

```text
3306/tcp open mysql MySQL 5.0.51a-3ubuntu5
```

### Interpretation

The two observations are different:

- The earlier MySQL scanner timed out.
- The later Nmap scan detected an open MySQL service and returned a version string.

The later result does not establish why the earlier scanner timed out. Different scanner implementations, connection handling, and protocol interactions can produce different outcomes.

This discrepancy should remain documented until further testing establishes the cause.

## Final Assessment

The following activities were completed successfully:

- Target connectivity validation.
- Nmap installation verification.
- Metasploit database connection restoration.
- Workspace creation and selection.
- Nmap integration through `db_nmap`.
- Host and service record inspection.
- Notes, vulnerability, credential, and loot inspection.
- Workspace statistics review.
- XML workspace export and file verification.

No exploitation, credential extraction, or vulnerability validation was performed.
