# blunderCA
mini project to setup an own root CA and a companion certbot to request certs

## schedule
- planing
  - monday + tuesday
- implementation
  - tuesday + wednesday
- hedging
  - wednesday + thursday
- presentation
  - thursday
friday : buffer

## Concept
Setting up an idempotent solution for a basic web server to test the general approach of implementing an internal/ personal CA.
The following tools will be used:
	• ansible (deployment)
		○ python (web server example → :10000)
		○ docker (optional podman)
		○ certbot (csr, renewal with hook)
		○ step-CA (as root CA → :9000)

As challenge type HTTP-01 will be used, csr and response by ACME
.crt of root CA (step-CA) will be distributed manually
.crt of root CA (step-CA) will be 

So the information flows roughly as follows:

user (trusts the rootCA.crt) ↔ web server ← cert (deployment hook) ← certbot ↔ root CA

## System Overview

<img width="972" height="582" alt="261130_prototype drawio" src="https://github.com/user-attachments/assets/8f80b923-743a-4842-9828-c0d5d2c0ec7e" />


## Assets / Determination of protection requirements

dev system (deplyoment + rootCA)
- ansible deployCA.yml deployment playbook
- ansible deployACME.yml deployment playbook
- config.yml
- secrets.yml
- inventory.ini
- user
- root user
- docker daemon
  - root CA user
  - private key (rootCA.crt)
  - rootCA.crt
  - CA credentials

host system 1 (Webserver)
- user
- root user
- docker daemon
    - container certbot
  - certbot user
  - private key (webserver.crt)
  - webserver.crt
  - certbot config
    - container webserver
  - webserver user
  - webserver data


--> Due to the short time the focus will be first (and likely solely) on the Dev and CA system which deploys the and hosts the root CA.

### damage scenarios
- Financial losses
  - low (No production or business-critical systems involved; restoring the test lab would require, at most, minimal effort.)
- Loss of reputation (negative internal and external perception)
  - low (An outage or a compromise of the test CA would have virtually no external impact and only minor consequences for the project.)
- Violation of laws, regulations, or contracts
  - low (No production contracts or services subject to regulatory requirements; this would only be a concern if actual personal or business data were being used.)
- Impairment of informational self-determination
  - low (As long as no actual personal data is processed, there is virtually no risk of such harm.)
- Impairment of the fulfillment of tasks
  - medium (Loss or corruption of the root CA could render the entire ACME test setup unusable, necessitating the recreation of the CA and all associated certificates.)
- Impairment of personal integrity
  - low (No impact on health or physical safety is expected.)


### Determination per Asset (only rooCA)

| asset | confidentiality | integrity | availability | reasoning |
| -------- | -------- | -------- | -------- | -------- |
| ansible deployCA.yml deployment playbook     | normal     | very high     | normal     | Defines the complete environment; manipulation can compromise the deployment, but it contains no sensitive data itself.     |
| ansible deployACME.yml deployment playbook | normal     | very high     | normal     | Defines the complete environment; manipulation can compromise the deployment, but it contains no sensitive data itself.     |
| config.yml | normal     | very high     | normal     | includes relevant information, but secrets are mentioned in the secrets.yml     |
| secrets.yml | very high     | very high     | normal     | Contains sensitive credentials and configuration; disclosure or manipulation can compromise the environment, but continuous availability is unnecessary.     |
| inventory.ini | normal     | normal     | normal     | just localhost, so maybe obsolete     |
| user | very high     | very high     | high     | is part of the sudo group and can therefore alter the whole system, must not act regularly     |
| root user | very high     | very high     | normal     | only needed for convenience as user is part of sudo already     |
| docker deamon | high     | very high     | very high     | Controls containers, networks and mounted data; compromise or failure affects the entire environment.     |
| root CA user | very high     | very high     | normal     | Controls the CA and sensitive key material; not regularly required after setup.     |
| private key (rootCA.crt) | very high     | very high     | normal     | Must remain strictly secret and unchanged; not regularly required for operation.     |
| rootCA.crt | normal     | very high     | normal     | Public trust anchor; manipulation breaks established trust, while constant availability is unnecessary.     |
| CA credentials | very high     | very high     | normal     | Enable privileged CA access and configuration; not regularly required during operation.     |
| TOTAL | very high | very high | very high | maximum principle |


## Risk Analysis

the following fundamental dangers are considered to be the most relevant

Probability = Possibility of occurence
Impact = amount of effects (regarding fulfillment of tasks as this was the main damage scenario

each are measured from 1 (low), normal (2), high (3), very high (4) based on this overview:
<img width="572" height="345" alt="Screenshot 2026-12-01 115239" src="https://github.com/user-attachments/assets/761f95c3-d8b6-4fd8-bc4c-680683d37cdd" />

--> no very high (4) since this is still a private project with no major impacts

- G 0.14 Espionage for information
	- Probability: 1
 	- Impact: 3 (private key)
  - Measures: restrict file permissions to the CA user/process,  encrypt secrets.yml (with sensitive Ansible variables), use restrictive file and folder privileges (like 600)  
- G 0.15 Eavesdropping
	- Probability: 2 (class)
 	- Impact: 2 (since TLS is used except HTTP-01 challenge)
  - Measures: only allow necessary ports (443/80 maybe 22 from pre-determined devices),  
- G 0.19 Disclosure of sensitive information
	- Probability: 2
 	- Impact: 3 (private key, but private project)
  - Measures: restrictive file permissions, use and encrypt secrets.yml
- G 0.21 Manipulation of Hard- or Software
	- Probability: 3
 	- Impact: 3
  - Measures: Restrict physical access to the CA host (in classroom), avoid privileged Docker containers and Ansible tasks, pin container images to defined versions instead of using latest
- G 0.22 Manipulation of Information
	- Probability: 2
 	- Impact: 3
  - Measures: Restrict write permissions, version configuration files (git), use hashes/ checksums for integrity checks
- G 0.23 Unauthorized access to IT systems
	- Probability: 3 (classroom)
 	- Impact: 3
  - Measures: strong passwords and SSH key authentication, 
- G 0.28 Software vulnerabilities or errors, use local firewall, restrict remote access to pre-determined systems, restrict physical access in the classroom, remove unnecessary user accounts
	- Probability: 3 (as PHP2shell, Java4shell, Android Kernel Vuln., ... have shown the probability and frequency are (at least) high)
 	- Impact: 3
  - Measures: Regularly install security updates, use maintained software versions, use trusted software, install only required packages, back up the CA before major updates
- G 0.30 Unauthorized use or administration of devices and systems
	- Probability: 2
 	- Impact: 3
  - Measures: Restrict sudo privileges, use dedicated accounts if applicable
- G 0.31 Incorrect use or administration of devices and systems
	- Probability: 3 (it is me)
 	- Impact: 2 (private project)
  - Measures: Automate deployment and configuration with Ansible instead of relying on manual changes, version files (git), document and test the recovery procedure
- G 0.36 Identity theft
	- Probability: 2 (root cert has to be distributed first)
 	- Impact: 3 (CA spoofing)
  - Measures: Protect the Root CA private key and CA credentials, ensure rootCA.crt fingerprint check (e.g. sha-256) is possible, replace the CA if its private key is compromised
- G 0.38 Misuse of personal data
	- Probability: 1
 	- Impact: 1 (just information as common name (hostname) and email address in csr)
  - Measures: collect only the data required for certificate testing
- G 0.39 Malicious software
	- Probability: 2 (I will use frameworks from the internet such as step-ca, certbot, ...)
 	- Impact: 3
  - Measures: obtain needed frameworks only from trusted sources, regular updates, run containers if applicable without privileges
- G 0.46 Loss of integrity of information requiring protection
	- Probability: 2
 	- Impact: 3 (e.g. private key)
  - Measures: Restrict modification permissions for the private key and CA configuration, version config (git), make the solution idempotent if applicable (defined versions instead of using latest for container images), document and verify the Root CA certificate fingerprint, test restoration of the CA environment

## Protective measures

| Nr. | Threat | Corresponding Measure | Implemented |
|---|---|---|---|
| 1.1 | G 0.14 Espionage for information | Restrict access to sensitive CA files to the required CA user/process. | [ ] |
| 1.2 | G 0.14 Espionage for information | Encrypt `secrets.yml` containing sensitive Ansible variables, e.g. using Ansible Vault. | [ ] |
| 1.3 | G 0.14 Espionage for information | Apply restrictive file and directory permissions to sensitive CA data, e.g. `600` for private key files where applicable. | [ ] |
| 2.1 | G 0.15 Eavesdropping | Allow only necessary network ports, e.g. 443 for HTTPS and 80 where required for the HTTP-01 challenge. | [ ] |
| 2.2 | G 0.15 Eavesdropping | Restrict SSH (port 22) access to predefined devices or systems. | [ ] |
| 3.1 | G 0.19 Disclosure of sensitive information | Apply restrictive file permissions to sensitive files such as private keys and credentials. | [ ] |
| 3.2 | G 0.19 Disclosure of sensitive information | Store sensitive Ansible variables in `secrets.yml` and encrypt the file, e.g. using Ansible Vault. | [ ] |
| 4.1 | G 0.21 Manipulation of Hardware or Software | Restrict physical access to the CA host where possible in the classroom environment. | [ ] |
| 4.2 | G 0.21 Manipulation of Hardware or Software | Avoid privileged Docker containers unless technically required. | [ ] |
| 4.3 | G 0.21 Manipulation of Hardware or Software | Avoid privileged Ansible tasks unless technically required. | [ ] |
| 4.4 | G 0.21 Manipulation of Hardware or Software | Pin container images to defined versions instead of using `latest`. | [ ] |
| 5.1 | G 0.22 Manipulation of Information | Restrict write permissions for sensitive CA files and configuration. | [ ] |
| 5.2 | G 0.22 Manipulation of Information | Version configuration files using Git. | [ ] |
| 5.3 | G 0.22 Manipulation of Information | Use cryptographic hashes/checksums for integrity verification of relevant files. | [ ] |
| 6.1 | G 0.23 Unauthorized access to IT systems | Use strong passwords for system and administrative accounts. | [ ] |
| 6.2 | G 0.23 Unauthorized access to IT systems | Use SSH key authentication for remote administration. | [ ] |
| 6.3 | G 0.23 Unauthorized access to IT systems | Use a local host firewall to restrict network access. | [ ] |
| 6.4 | G 0.23 Unauthorized access to IT systems | Restrict remote access to predefined systems or devices. | [ ] |
| 6.5 | G 0.23 Unauthorized access to IT systems | Restrict physical access to the CA host where possible in the classroom environment. | [ ] |
| 6.6 | G 0.23 Unauthorized access to IT systems | Remove or disable unnecessary user accounts. | [ ] |
| 7.1 | G 0.28 Software vulnerabilities or errors | Regularly install security updates for the operating system and relevant software. | [ ] |
| 7.2 | G 0.28 Software vulnerabilities or errors | Use maintained and supported software versions. | [ ] |
| 7.3 | G 0.28 Software vulnerabilities or errors | Obtain software and dependencies only from trusted sources. | [ ] |
| 7.4 | G 0.28 Software vulnerabilities or errors | Install only packages and software required for the test environment. | [ ] |
| 7.5 | G 0.28 Software vulnerabilities or errors | Back up the CA before performing major software or system updates. | [ ] |
| 8.1 | G 0.30 Unauthorized use or administration of devices and systems | Restrict `sudo` privileges to required users and operations. | [ ] |
| 8.2 | G 0.30 Unauthorized use or administration of devices and systems | Use dedicated service or administrative accounts where applicable. | [ ] |
| 9.1 | G 0.31 Incorrect use or administration of devices and systems | Automate deployment and configuration with Ansible instead of relying on manual changes where possible. | [ ] |
| 9.2 | G 0.31 Incorrect use or administration of devices and systems | Version Ansible playbooks and configuration files using Git. | [ ] |
| 9.3 | G 0.31 Incorrect use or administration of devices and systems | Document the recovery procedure for the CA environment. | [ ] |
| 9.4 | G 0.31 Incorrect use or administration of devices and systems | Test the documented recovery procedure. | [ ] |
| 10.1 | G 0.36 Identity theft | Protect the Root CA private key and administrative CA credentials against unauthorized access. | [ ] |
| 10.2 | G 0.36 Identity theft | Provide a SHA-256 fingerprint of `rootCA.crt` so that its authenticity can be verified before establishing trust. | [ ] |
| 10.3 | G 0.36 Identity theft | Replace the Root CA and affected certificates if the Root CA private key is compromised. | [ ] |
| 11.1 | G 0.38 Misuse of personal data | Collect and process only the data required for certificate testing. | [ ] |
| 12.1 | G 0.39 Malicious software | Obtain required frameworks and software, such as step-ca and Certbot, only from trusted sources. | [ ] |
| 12.2 | G 0.39 Malicious software | Regularly install security updates for the host system, containers and relevant software. | [ ] |
| 12.3 | G 0.39 Malicious software | Run containers without privileged access unless technically required. | [ ] |
| 13.1 | G 0.46 Loss of integrity of information requiring protection | Restrict modification permissions for the Root CA private key and CA configuration. | [ ] |
| 13.2 | G 0.46 Loss of integrity of information requiring protection | Version CA configuration files using Git. | [ ] |
| 13.3 | G 0.46 Loss of integrity of information requiring protection | Make automated deployments reproducible and idempotent where applicable, including the use of defined container image versions instead of `latest`. | [ ] |
| 13.4 | G 0.46 Loss of integrity of information requiring protection | Document the expected SHA-256 fingerprint of the Root CA certificate and verify it where required. | [ ] |
| 13.5 | G 0.46 Loss of integrity of information requiring protection | Test restoration of the CA environment and its required data. | [ ] |


## ToDos/Ideas:
- implement DNS-01-challenge (I have no DNS which I can use)
- adjust certbot config further to enable usage of other/ public CAs (e.g. Lets Encrypt)
- also determinate the risks for the host system 1 (webserver)
