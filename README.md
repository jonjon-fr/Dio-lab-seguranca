# DIO Cybersecurity Lab

## Project Objective

This project aims to develop practical cybersecurity skills through controlled security testing in an isolated virtual environment using Kali Linux and Metasploitable 2.

The laboratory focuses on network reconnaissance, service enumeration, authentication weaknesses, evidence collection, and security mitigation strategies.

The project was developed as part of a practical cybersecurity challenge provided by DIO (Digital Innovation One).

## Laboratory Environment

The laboratory was configured using Oracle VirtualBox with the following components:

| Component | Configuration |
|---|---|
| Host operating system | Windows 11 |
| Virtualization platform | Oracle VirtualBox |
| Security testing machine | Kali Linux |
| Target machine | Metasploitable 2 |
| Network configuration | Host-only Adapter |
| Network subnet | 192.168.56.0/24 |
| Target IP address | 192.168.56.101 |

The practical exercises were conducted in an isolated and authorized laboratory environment.

## Tools Used

- **Nmap:** network reconnaissance, port scanning, service identification, and operating system detection attempts.
- **Medusa 2.3:** automated authentication security testing.
- **Enum4linux 0.9.1:** SMB enumeration.
- **FTP client:** FTP connection and authentication testing.
- **smbclient:** SMB connection and share enumeration attempts.
- **Ping:** network connectivity testing.
- **Ifconfig:** network interface inspection.
- **Linux terminal utilities:** wordlist management, output collection, and evidence inspection.

## 1. Network Reconnaissance

### Methodology

The initial stage involved inspecting network interfaces, discovering hosts, testing connectivity, scanning ports, identifying services, and attempting operating system detection.

The following commands were recovered from the Kali Linux command history.

```bash
ifconfig
```

```bash
nmap -v 192.168.56.0/24
```

```bash
nmap -sn 192.168.56.0/24
```

```bash
ping -c 3 192.168.56.101
```

Service identification:

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.101
```

Operating system detection attempt:

```bash
sudo nmap -O 192.168.56.101
```

Additional network and service assessment:

```bash
sudo nmap -A 192.168.56.101
```

Additional commands recorded in the history (complete outputs unavailable):

```bash
nmap -v -sM 192.168.56.100-110
nmap -v -sU 192.168.56.101 -p 21,22,23,445,3306
sudo nmap -v -sU 192.168.56.100-102 -p 21,22,23,445,3306
sudo nmap -v 192.168.56.101
sudo nmap -sV -p 22 192.168.56.101
sudo nmap -p 21-445 192.168.56.101
nmap -p 22 --script ssh-hostkey 192.168.56.101
```

These commands document attempted TCP and UDP assessments, not independently verified findings.

The Maimon scan output was filtered and saved using:

```bash
nmap -v -sM 192.168.56.100-200 | grep 192 > varredura.txt
```

### Results

- 98 IP addresses, ranging from 192.168.56.103 to 192.168.56.200, were reported as host down.
- The addresses 192.168.56.100, 192.168.56.101, and 192.168.56.102 each had 1,000 ports reported in ignored states.
- No open ports were explicitly identified in the preserved scan output.

### Limitations

The saved report contains filtered output rather than the complete Nmap report.

The command history documents additional reconnaissance activities, but their complete outputs were not preserved.

Therefore, specific open ports, service versions, and operating system detection results cannot be independently confirmed from `varredura.txt`.

### Evidence

`varredura.txt`

## 2. Wordlist Preparation

User and password lists were created using Linux terminal utilities for the controlled authentication exercises.

The following files were prepared:

| File | Purpose |
|---|---|
| users.txt | FTP username list |
| pass.txt | FTP password list |
| smb_users.txt | SMB username list |
| senhas_spray.txt | SMB password list |

The command history contains typing errors and filename corrections during the preparation process.

The following creation commands were recorded:

```bash
echo -e "user\mmsfadmin\nadmin\nroot" > users.txt
echo -e "123456\npassword\nquerty\nmsfadmin" > pass.txt
echo -e "user\nmsfadmin\nservice" > smb.users.txt
echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt
```

The first command contains an apparent escape-sequence error (`\m` instead of `\n`). It is reproduced as recorded, not as a validated creation procedure. The history does not establish how the final FTP username list acquired its reported values.

The SMB username file was renamed using:

```bash
mv smb.users.txt smb_users.txt
```

The existence and size of the four wordlist files were verified.

Their effective test values were identified from the preserved Medusa authentication reports. However, the complete output of the final independent wordlist content inspection was not preserved.

## 3. FTP Authentication Testing

### Methodology

FTP authentication testing was conducted against Metasploitable 2 using Medusa and locally prepared username and password lists.

The FTP client was also used to attempt direct authentication.

The recorded Medusa execution used the FTP module, four usernames, four passwords, and six concurrent login tests. Its output was saved to `medusa_ftp.txt` using `tee`.

Recorded execution (history entry 75):

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6 | tee medusa_ftp.txt
```

Direct FTP connection command:

```bash
ftp 192.168.56.101
```

### Results

| Item | Result |
|---|---|
| Tool | Medusa 2.3 |
| Execution date | 29/12/2026 |
| Execution time | 17:59:42–17:59:48 |
| Usernames tested | 4 |
| Passwords tested | 4 |
| Recorded credential checks | 16 |
| Valid credential combinations reported | 1 |
| Test status | Successful, as reported by Medusa |

The tested usernames were `user`, `msfadmin`, `admin`, and `root`.

The tested passwords were `password`, `123456`, `querty`, and `msfadmin`.

The original spelling of `querty` has been preserved.

Medusa reported successful authentication using the default Metasploitable laboratory credentials.

Recorded result:

`ACCOUNT FOUND [SUCCESS]`

### Validation and Limitations

Successful authentication through the FTP client was reported during the practical exercise.

However, the preserved Medusa report does not independently demonstrate the FTP client session.

The confirmed documentary evidence is the successful authentication result reported by Medusa.

### Security Implications

Default and weak credentials can expose FTP services to unauthorized authentication.

Traditional FTP also transmits authentication information without encryption.

### Evidence

`medusa_ftp.txt`

## 4. DVWA Authentication Testing

### Methodology

Automated web authentication testing was attempted against the Damn Vulnerable Web Application (DVWA) login page.

Initial attempts involved the Medusa HTTP module. Subsequent attempts used the web-form module.

The available module options were inspected using:

```bash
medusa -M http -q
```

```bash
medusa -M web-form -q
```

A negative control using intentionally invalid credentials was performed to evaluate authentication failure detection.

The command history records attempts to configure the login form parameters and the authentication failure signal.

Several attempts contained typing and configuration errors.

The history records malformed HTTP-module attempts (entries 47–48) and web-form negative-control attempts (entries 83–85). These are documented as unsuccessful or inconclusive configuration attempts, not as a validated authentication procedure.

### Observed HTTP Behavior

- POST request: HTTP 302 (Redirect).
- Redirect destination: login.php.
- Subsequent GET request: HTTP 200 (OK).
- Authentication failure message: "Login failed".

### Technical Limitations

The automated authentication procedure encountered difficulties associated with HTTP redirection and reliable identification of the authentication failure message.

The available evidence does not establish that the Medusa configuration reliably distinguished successful authentication from failed authentication.

The exact underlying cause of the detection failure was not independently established.

### Results

**Test status: Inconclusive.**

No valid DVWA credential discovery or successful automated authentication was confirmed.

This exercise demonstrates the importance of validating automated web authentication tools against known negative controls before accepting their results.

## 5. SMB Enumeration

### Methodology

SMB enumeration was performed using Enum4linux against the Metasploitable 2 virtual machine.

The output was displayed in the terminal and saved to a text file.

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```

The saved report was subsequently inspected using:

```bash
less enum4_output.txt
```

### Results

| Item | Finding |
|---|---|
| Tool | Enum4linux 0.9.1 |
| Execution date | 29/12/2026 |
| Execution time | 12:41:08–12:44:57 |
| Hostname | METASPLOITABLE |
| Workgroup | WORKGROUP |
| Samba version | 3.0.20-Debian |
| Anonymous SMB sessions | Permitted |
| Accounts in the main enumeration list | 35 |
| Identified SMB shares | 5 |
| Password complexity | Disabled |
| Account lockout threshold | None identified |

### Identified SMB Shares

- print$
- tmp
- opt
- IPC$
- ADMIN$

The `tmp` share permitted anonymous mapping and directory listing.

Anonymous write access to this share was not confirmed.

Anonymous access to `ADMIN$` was denied.

Additional account and group information was obtained through RID cycling.

RID cycling results were not added to the main account count because they included repeated records and group information.

### Password Policy Limitations

The minimum password length was reported inconsistently:

- One query reported five characters.
- Another query reported zero characters.

The actual enforced minimum password length could not be conclusively established.

### Security Implications

Anonymous SMB sessions may expose account names, shared resources, and system information.

Weak password policies and the absence of an identified account lockout threshold may increase exposure to unauthorized authentication attempts.

The obsolete Samba version represents an additional security concern.

### Evidence

`enum4_output.txt`

## 6. SMB Authentication Testing

### Methodology

SMB authentication testing was performed using the SMBNT module of Medusa and the locally prepared username and password lists.

The final recorded execution used three usernames and four passwords. Both standard output and standard error were captured in `medusa_smb.txt`.

Recorded execution (history entry 88):

```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50 2>&1 | tee medusa_smb.txt
```

An earlier attempt referenced the SMB username filename before it was renamed. The history also records a search for the reported success marker:

```bash
grep "ACCOUNT FOUND" medusa_smb.txt
```

The exercise was initially planned as a password spraying activity.

However, the recorded execution performed multiple password attempts against individual usernames.

Therefore, the executed procedure is classified as automated credential testing rather than classical password spraying.

### Results

| Item | Result |
|---|---|
| Tool | Medusa 2.3 |
| Execution date | 29/12/2026 |
| Execution time | 18:54:48–18:54:54 |
| Usernames tested | 3 |
| Passwords tested | 4 |
| Recorded credential checks | 12 |
| Valid credential combinations reported | 1 |
| Test status | Successful, as reported by Medusa |

The tested usernames were `user`, `msfadmin`, and `service`.

The tested passwords were `password`, `123456`, `Welcome123`, and `msfadmin`.

Medusa reported successful authentication using the default Metasploitable laboratory credentials.

The tool also reported:

`SUCCESS (ADMIN$ - Access Allowed)`

### Independent Validation Attempt

The following command was recorded in the terminal history:

```bash
smbclient -L //192.168.56.101 -U msfadmin
```

However, sufficient output was not preserved to independently confirm the result.

Additionally, listing available SMB shares does not, by itself, establish successful access to a specific administrative share.

Consequently, administrative share access remains a tool-reported finding rather than an independently verified result.

### Security Implications

Weak or default credentials may permit unauthorized authentication to SMB services.

If administrative share access is independently confirmed, the potential security impact may be greater.

### Evidence

`medusa_smb.txt`

## 7. Documentation and Evidence

The practical activities were documented using the Kali Linux command history and saved terminal outputs.

The following eight files were verified as existing and non-empty in the Kali Linux home directory.

| File | Approximate size | Description |
|---|---|---|
| varredura.txt | 5.0 KB | Filtered Nmap scan output |
| enum4_output.txt | 12 KB | SMB enumeration report |
| medusa_ftp.txt | 2.6 KB | FTP authentication report |
| medusa_smb.txt | 2.1 KB | SMB authentication report |
| users.txt | 25 bytes | FTP username list |
| pass.txt | 32 bytes | FTP password list |
| smb_users.txt | 22 bytes | SMB username list |
| senhas_spray.txt | 36 bytes | SMB password list |

The command history was recovered using:

```bash
history
```

The evidence files were inspected using Linux terminal utilities, including `cat`, `less`, `grep`, and `ls`.

The recovered history contains 99 numbered entries. The command history establishes which commands were entered but does not independently establish that every command executed successfully.

The authentication and enumeration findings are based on the preserved reports and the documented laboratory observations.

No complete DVWA authentication report was preserved.

## 8. Summary of Results

| Exercise | Result |
|---|---|
| Network reconnaissance | Performed; preserved output is limited |
| FTP authentication | Successful authentication reported by Medusa |
| DVWA authentication | Inconclusive |
| SMB enumeration | Completed with documented findings |
| SMB authentication | Successful authentication reported by Medusa |
| SMB administrative share access | Reported by Medusa; not independently verified |
| Classical password spraying | Planned but not demonstrated by the recorded execution |

## 9. Security Mitigation Recommendations

### Authentication Security

- Replace default credentials.
- Enforce strong, unique passwords.
- Prevent password reuse across services.
- Implement appropriate authentication rate limiting.
- Configure account lockout policies that balance security and service availability.
- Apply multi-factor authentication where supported.

### FTP Security

- Replace traditional FTP with secure alternatives such as SFTP or appropriately configured FTPS.
- Restrict access to authorized users and systems.
- Monitor successful and failed authentication attempts.

### SMB Security

- Disable unnecessary anonymous SMB sessions.
- Restrict access to shared resources.
- Apply the principle of least privilege.
- Remove unnecessary administrative privileges.
- Update obsolete Samba versions and disable insecure legacy protocols where possible.
- Monitor authentication and share access events.

### Web Application Security

- Implement appropriate login rate limiting.
- Use secure session management.
- Protect authentication forms against automated abuse.
- Monitor suspicious authentication activity.
- Validate authentication responses and error handling.

### Network Security

- Apply network segmentation.
- Restrict unnecessary network services.
- Maintain updated operating systems and applications.
- Implement appropriate firewall rules.
- Collect and monitor relevant security logs.

These measures are recommendations derived from the laboratory assessment. Their implementation was not part of the documented practical exercises.

## 10. Lessons Learned

- Default and weak credentials represent significant security risks.
- Network reconnaissance and service enumeration provide valuable information for security assessments.
- Anonymous SMB sessions may expose sensitive system information.
- Automated authentication tools may produce misleading results when incorrectly configured.
- Negative controls are important when validating authentication testing methodologies.
- Tool-reported findings should be independently validated whenever possible.
- Automated credential testing and classical password spraying are distinct methodologies.
- Command history and execution evidence serve different purposes.
- Technical limitations and inconclusive results must be documented accurately.

## 11. Final Conclusion

This project provided practical experience in network reconnaissance, authentication security testing, SMB enumeration, evidence collection, and security analysis.

The FTP and SMB authentication exercises identified weak default laboratory credentials, as reported by Medusa.

SMB enumeration identified anonymous access, exposed system information, weak password policy indicators, and obsolete software.

The DVWA authentication exercise remained inconclusive because reliable automated authentication failure detection could not be established.

The planned password spraying exercise resulted in automated credential testing rather than a verified classical password spraying procedure.

The project demonstrates the importance of controlled testing, evidence-based conclusions, independent validation, and accurate documentation of technical limitations.

All tests were conducted exclusively against authorized laboratory systems.