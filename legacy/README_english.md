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
- G 0.15 Eavesdropping
	- Probability: 2 (class)
 	- Impact: 2 (since TLS is used except HTTP-01 challenge)
- G 0.19 Disclosure of sensitive information
	- Probability: 2
 	- Impact: 3 (private key, but private project)
- G 0.21 Manipulation of Hard- or Software
	- Probability: 3
 	- Impact: 3
- G 0.22 Manipulation of Information
	- Probability: 2
 	- Impact: 3
- G 0.23 Unauthorized access to IT systems
	- Probability: 3 (classroom)
 	- Impact: 3
- G 0.28 Software vulnerabilities or errors, use local firewall, restrict remote access to pre-determined systems, restrict physical access in the classroom, remove unnecessary user accounts
	- Probability: 3 (as PHP2shell, Java4shell, Android Kernel Vuln., ... have shown the probability and frequency are (at least) high)
 	- Impact: 3
- G 0.30 Unauthorized use or administration of devices and systems
	- Probability: 2
 	- Impact: 3
- G 0.31 Incorrect use or administration of devices and systems
	- Probability: 3 (it is me)
 	- Impact: 2 (private project)
- G 0.36 Identity theft
	- Probability: 2 (root cert has to be distributed first)
 	- Impact: 3 (CA spoofing)
- G 0.38 Misuse of personal data
	- Probability: 1
 	- Impact: 1 (just information as common name (hostname) and email address in csr)
- G 0.39 Malicious software
	- Probability: 2 (I will use frameworks from the internet such as step-ca, certbot, ...)
 	- Impact: 3
- G 0.46 Loss of integrity of information requiring protection
	- Probability: 2
 	- Impact: 3 (e.g. private key)

## Protective measures

To protect against the evaluated risks the following measures will be evaluated. As this is a time limited school project I will only focus on the system component (SYS 1.1 general Webserver). This means, that the following risks are not mitigated as in the system component SYS1.1 there are no measures mentioned for them (and are therefore mentioned in the ToDo to implement later)

| Threat | BSI Requirement | Measure | Implemented |
|---|---|---|---|
| G 0.14 Espionage for information | SYS.1.1.A1 | Access protection and use | [ ] |
| G 0.14 Espionage for information | SYS.1.1.A2 | Authentication on servers | [ ] |
| G 0.14 Espionage for information | SYS.1.1.A6 | Deactivation of unnecessary services | [ ] |
| G 0.14 Espionage for information | SYS.1.1.A19 | Local packet filtering | [ ] |
| G 0.14 Espionage for information | SYS.1.1.A33 | Active management of root certificates | [ ] |
| G 0.14 Espionage for information | SYS.1.1.A34 | Disk encryption | [ ] |
| G 0.14 Espionage for information | SYS.1.1.A35 | Creation and maintenance of an operations manual | [ ] |
| G 0.14 Espionage for information | SYS.1.1.A39 | Central management of server security policies | N/A |
| G 0.15 Eavesdropping | – | No directly assigned measure in the provided SYS.1.1 mapping | – |
| G 0.19 Disclosure of sensitive information | SYS.1.1.A2 | Authentication on servers | [ ] |
| G 0.19 Disclosure of sensitive information | SYS.1.1.A6 | Deactivation of unnecessary services | [ ] |
| G 0.19 Disclosure of sensitive information | SYS.1.1.A11 | Definition of a security policy for servers | [ ] |
| G 0.19 Disclosure of sensitive information | SYS.1.1.A12 | Planning the use of servers | [ ] |
| G 0.19 Disclosure of sensitive information | SYS.1.1.A13 | Procurement of servers | N/A |
| G 0.19 Disclosure of sensitive information | SYS.1.1.A16 | Secure installation and basic configuration of servers | [ ] |
| G 0.19 Disclosure of sensitive information | SYS.1.1.A19 | Local packet filtering | [ ] |
| G 0.19 Disclosure of sensitive information | SYS.1.1.A21 | Server operation documentation | [ ] |
| G 0.19 Disclosure of sensitive information | SYS.1.1.A22 | Integration into contingency planning | [ ] |
| G 0.19 Disclosure of sensitive information | SYS.1.1.A23 | System and server monitoring | [ ] |
| G 0.19 Disclosure of sensitive information | SYS.1.1.A24 | Security checks for servers | [ ] |
| G 0.19 Disclosure of sensitive information | SYS.1.1.A33 | Active management of root certificates | [ ] |
| G 0.19 Disclosure of sensitive information | SYS.1.1.A34 | Disk encryption | [ ] |
| G 0.19 Disclosure of sensitive information | SYS.1.1.A35 | Creation and maintenance of an operations manual | [ ] |
| G 0.19 Disclosure of sensitive information | SYS.1.1.A39 | Central management of server security policies | N/A |
| G 0.21 Manipulation of Hardware or Software | SYS.1.1.A1 | Access protection and use | [ ] |
| G 0.21 Manipulation of Hardware or Software | SYS.1.1.A5 | Protection of interfaces | [ ] |
| G 0.21 Manipulation of Hardware or Software | SYS.1.1.A6 | Deactivation of unnecessary services | [ ] |
| G 0.21 Manipulation of Hardware or Software | SYS.1.1.A27 | Host-based intrusion detection | [ ] |
| G 0.21 Manipulation of Hardware or Software | SYS.1.1.A34 | Disk encryption | [ ] |
| G 0.21 Manipulation of Hardware or Software | SYS.1.1.A35 | Creation and maintenance of an operations manual | [ ] |
| G 0.21 Manipulation of Hardware or Software | SYS.1.1.A36 | Securing the boot process | [ ] |
| G 0.21 Manipulation of Hardware or Software | SYS.1.1.A38 | Host hardening using a read-only file system | [ ] |
| G 0.22 Manipulation of Information | SYS.1.1.A27 | Host-based intrusion detection | [ ] |
| G 0.22 Manipulation of Information | SYS.1.1.A35 | Creation and maintenance of an operations manual | [ ] |
| G 0.22 Manipulation of Information | SYS.1.1.A37 | Isolation of security-critical applications and OS components | [ ] |
| G 0.23 Unauthorized access to IT systems | SYS.1.1.A2 | Authentication on servers | [ ] |
| G 0.23 Unauthorized access to IT systems | SYS.1.1.A5 | Protection of interfaces | [ ] |
| G 0.23 Unauthorized access to IT systems | SYS.1.1.A6 | Deactivation of unnecessary services | [ ] |
| G 0.23 Unauthorized access to IT systems | SYS.1.1.A19 | Local packet filtering | [ ] |
| G 0.23 Unauthorized access to IT systems | SYS.1.1.A21 | Server operation documentation | [ ] |
| G 0.23 Unauthorized access to IT systems | SYS.1.1.A27 | Host-based intrusion detection | [ ] |
| G 0.23 Unauthorized access to IT systems | SYS.1.1.A31 | Use of execution control | [ ] |
| G 0.23 Unauthorized access to IT systems | SYS.1.1.A33 | Active management of root certificates | [ ] |
| G 0.23 Unauthorized access to IT systems |


respectively this inverted overview will be used as a basis for the measure imoplementations

| BSI Requirement | Measure | Related Evaluated Threat(s) | Applicable to Test System | Implemented |
|---|---|---|---|---|
| SYS.1.1.A1 | Access protection and use | G 0.14, G 0.21 | Yes | [ ] |
| SYS.1.1.A2 | Authentication on servers | G 0.14, G 0.19, G 0.23, G 0.31 | Yes | [ ] |
| SYS.1.1.A5 | Protection of interfaces | G 0.21, G 0.23 | Yes | [ ] |
| SYS.1.1.A6 | Deactivation of unnecessary services | G 0.14, G 0.19, G 0.21, G 0.23 | Yes | [ ] |
| SYS.1.1.A9 | Use of antivirus software on servers | G 0.39 | To be evaluated | [ ] |
| SYS.1.1.A11 | Definition of a security policy for servers | G 0.19, G 0.31 | Yes | [ ] |
| SYS.1.1.A12 | Planning the use of servers | G 0.19 | Yes | [ ] |
| SYS.1.1.A13 | Procurement of servers | G 0.19 | No / Not applicable | N/A |
| SYS.1.1.A16 | Secure installation and basic configuration of servers | G 0.19, G 0.30 | Yes | [ ] |
| SYS.1.1.A19 | Local packet filtering | G 0.14, G 0.19, G 0.23 | Yes | [ ] |
| SYS.1.1.A21 | Server operation documentation | G 0.19, G 0.23, G 0.39, G 0.46 | Yes | [ ] |
| SYS.1.1.A22 | Integration into contingency planning | G 0.19, G 0.28 | Yes | [ ] |
| SYS.1.1.A23 | System and server monitoring | G 0.19, G 0.28, G 0.30, G 0.31 | Yes | [ ] |
| SYS.1.1.A24 | Security checks for servers | G 0.19 | Yes | [ ] |
| SYS.1.1.A25 | Controlled decommissioning of a server | G 0.28, G 0.31 | Yes | [ ] |
| SYS.1.1.A27 | Host-based intrusion detection | G 0.21, G 0.22, G 0.23, G 0.31, G 0.39 | To be evaluated | [ ] |
| SYS.1.1.A30 | One service per server | G 0.28 | Yes | [ ] |
| SYS.1.1.A31 | Use of execution control | G 0.23, G 0.39 | To be evaluated | [ ] |
| SYS.1.1.A33 | Active management of root certificates | G 0.14, G 0.19, G 0.23 | Yes | [ ] |
| SYS.1.1.A34 | Disk encryption | G 0.14, G 0.19, G 0.21, G 0.46 | Yes | [ ] |
| SYS.1.1.A35 | Creation and maintenance of an operations manual | G 0.14, G 0.19, G 0.21, G 0.22, G 0.28 | Yes | [ ] |
| SYS.1.1.A36 | Securing the boot process | G 0.21 | To be evaluated | [ ] |
| SYS.1.1.A37 | Isolation of security-critical applications and OS components | G 0.22, G 0.31, G 0.39, G 0.46 | Yes | [ ] |
| SYS.1.1.A38 | Host hardening using a read-only file system | G 0.21, G 0.28, G 0.39, G 0.46 | To be evaluated | [ ] |
| SYS.1.1.A39 | Central management of server security policies | G 0.14, G 0.19, G 0.23, G 0.30, G 0.31 | No / Not applicable | N/A |



## ToDos/Ideas:
- implement DNS-01-challenge (I have no DNS which I can use)
- adjust certbot config further to enable usage of other/ public CAs (e.g. Lets Encrypt)
- also determinate the risks for the host system 1 (webserver)
- evaluted counter measures as well for the risks G 0.15, G 0.36 G 0.38 and other components (application, ....) 
