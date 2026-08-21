# Detecting and Recovering from Ransomware Attacks Using Windows Defender and Shadow Copies

## Project Overview
This graduation project focuses on endpoint security mechanisms for detecting and mitigating ransomware threats in a Windows environment. The project demonstrates proactive defense using Windows Defender combined with volume shadow copies (VSS) to enable swift file recovery and minimize data loss during ransomware incidents.

## Key Features & Implementations
- **Threat Detection & Mitigation:** Utilized Windows Defender Antivirus and exploit protection rules to detect and block simulated ransomware behaviors.
- **Data Protection & Recovery:** Configured and managed Volume Shadow Copy Service (VSS) to maintain secure, automated point-in-time system and file snapshots.
- **Incident Response Workflow:** Established an end-to-end recovery process to restore encrypted or compromised files without paying a ransom.
- **System Hardening:** Implemented security policies to restrict unauthorized modifications to shadow copies and security tools.

## Technologies & Tools Used
- **Operating Systems:** Windows Server / Windows Client Environment
- **Security Tools:** Windows Defender Antivirus, Exploit Guard, PowerShell
- **Backup & Recovery:** Volume Shadow Copy Service (VSS), Shadow copies management (`vssadmin`)
