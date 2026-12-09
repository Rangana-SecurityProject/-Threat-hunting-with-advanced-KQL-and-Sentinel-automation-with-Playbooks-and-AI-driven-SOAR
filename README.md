<h1>Threat hunting with advanced KQL and Sentinel automation with Playbooks-and AI-driven SOAR</h1>

<h2>Project Objective</h2>

To build a cloud-native threat hunting and incident response platform using Microsoft Sentinel, advanced KQL, automation playbooks, and AI-driven SOAR techniques to detect, investigate, and respond to cybersecurity threats efficiently while demonstrating practical SOC analyst and security engineering skills.


<h2>Skills Learned</h2>

- Advanced KQL Threat Hunting and Security Log Analysis
- SOC analyst methodologies and threat hunting techniques
- MITRE ATT&CK framework mapping and threat analysis
- SOAR Playbook Development with Azure Logic Apps
- Incident Detection, Investigation, and Response
- AI-Driven Security Operations and Threat Intelligence

<h2>Architecture</h2>

- Microsoft Entra ID
- Microsoft Sentinel
- Log Analytics Workspace
- Data collection end point  
- Data collection rules
- Custom Log Ingestion (Postman)
- Azure Logic Apps
- Microsoft Defender XDR
- Security Copilot Integration

<h2>Key Features</h2> 
  
- Real-time log ingestion
- Advanced threat hunting
- Custom analytics rules
- Automated incident response
- AI-assisted investigations
- Security alert generation

<h2>Threat Hunting Scenarios</h2>

<h3> Failed login detection</h3>
<p>Each and every devices and services connected to a organization network generates logs. To determine from good to malicious, Analyst has to know the logs, how they looks, how to interpret and what malicious actions they indicate  </p>
<p>It is common that a genuine user forgot passwords and try multiple time access to a resource. But for the security purpose we need to implement solutions to strengthen organization security posture. Such as:  </p>

- Multi-Factor Authentication (MFA)
- Conditional Access Policies
- Smart Lockout Protection
- KQL-based Brute-Force Detection
- Sentinel Analytics Rules
- Automated SOAR Response Playbooks
- Risk-Based Sign-In Monitoring
- Incident Creation and Alert Triage

<p> When Windows failed logins attempts occurs device generates a log in Security events with a EVENT ID 4625. (success login 4626) we can simply filter out those failed attempts with the ID
  
<img width="1898" height="884" alt="image" src="https://github.com/user-attachments/assets/b9b856ae-837a-426e-b08d-0b68ebeed857" />

To filter high volume failed logins by User, groups with necessary information and display the highest count first refer to the below KQL quarry image.

<img width="1897" height="879" alt="image" src="https://github.com/user-attachments/assets/2fd6bcc9-d2e7-42df-b30b-e7e587a41632" />


</p>


<h3> Brute-force attack identification</h3> 
<h3> Privilege escalation monitoring</h3>
<h3> Suspicious PowerShell execution</h3>
<h3> Anomalous user activity detection</h3>

<h2>Automation and SOAR</h2
                         
- Automated alert enrichment
- Incident notification workflows
- Security response playbooks
- Threat intelligence integration
- Automated remediation actions

<h2>MITRE ATT&CK Mapping</h2>

- Initial Access
- Execution
- Persistence
- Privilege Escalation
- Defense Evasion
- Discovery
- Lateral Movement

<h2>Challenges and Lessons Learned</h2>

- Custom log ingestion troubleshooting
- KQL query optimization
- Data normalization techniques
- Alert tuning and noise reduction
- Incident investigation workflows

<h2>Future Enhancements</h2>
- Machine learning-based detections
- Additional data connectors
- Advanced threat intelligence feeds
- Automated containment actions
- Enhanced Security Copilot integration
