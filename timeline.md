
# Lab 10 – Investigation Timeline

## 2026-12-03

| Sequence | Activity | Command / Action | Outcome |
|---|---|---|---|
| 01 | Target connectivity validation | `ping -c 4 192.168.174.129` | 4/4 packets received; 0% loss |
| 02 | Nmap verification | `nmap --version` | Nmap 7.94SVN available |
| 03 | Metasploit launch | `msfconsole` | Framework launched |
| 04 | Initial database check | `db_status` | PostgreSQL selected, no connection |
| 05 | Ubuntu PostgreSQL service check | `sudo service postgresql status` | Service unit not found |
| 06 | PostgreSQL service start attempt | `sudo service postgresql start` | Failed because service unit was unavailable |
| 07 | Metasploit database startup | `msfdb start` | Existing database reported running |
| 08 | Database reconnection | Relaunched `msfconsole`; ran `db_status` | PostgreSQL connection successful |
| 09 | Workspace review | `workspace` | Existing workspaces identified |
| 10 | Workspace creation | `workspace -a Lab10-Database-Management` | New workspace created |
| 11 | Workspace selection | `workspace Lab10-Database-Management` | Dedicated workspace selected |
| 12 | Baseline host inspection | `hosts` | No host records initially |
| 13 | Baseline service inspection | `services` | No service records initially |
| 14 | Baseline notes inspection | `notes` | No note records initially |
| 15 | Nmap integration | `db_nmap -sV -p 21,22,80,139,445,3306 192.168.174.129` | Six open TCP services detected |
| 16 | Host record verification | `hosts` | One Linux server record |
| 17 | Service record verification | `services` | Six service records |
| 18 | Notes inspection | `notes` | Zero records |
| 19 | Vulnerability inspection | `vulns` | Zero records |
| 20 | Credential inspection | `creds` | Zero records |
| 21 | Loot inspection | `loot` | Zero records |
| 22 | Workspace statistics | `workspace -v` | Record counts reviewed across three workspaces |
| 23 | Export command help | `db_export -h` | XML and pwdump formats listed |
| 24 | Workspace export | `db_export -f xml /tmp/Lab10-Database-Management.xml` | XML export completed |
| 25 | Export verification | `ls -lh /tmp/Lab10-Database-Management.xml` | File verified; approximately 11 KB |
| 26 | Target IP verification | `ifconfig` on Metasploitable 2 | Target confirmed as 192.168.174.129 |

## Final Status

- [x] Target connectivity verified
- [x] Nmap availability verified
- [x] Metasploit database connection restored
- [x] Dedicated workspace created
- [x] Workspace selected and verified
- [x] Nmap scan executed through Metasploit
- [x] Host and service records inspected
- [x] Notes, vulnerabilities, credentials, and loot inspected
- [x] Workspace statistics reviewed
- [x] XML export completed
- [x] Export file verified

**Lab status: Completed**
