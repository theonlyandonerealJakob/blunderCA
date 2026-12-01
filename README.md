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

- G 0.14 Espionage for information
- G 0.15 Eavesdropping
- G 0.19 Disclosure of sensitive information
- G 0.21 Manipulation of Hard- or Software
- G 0.22 Manipulation of Information
- G 0.23 Unauthorized access to IT systems
- G 0.28 Software vulnerabilities or errors
- G 0.30 Unauthorized use or administration of devices and systems
- G 0.31 Incorrect use or administration of devices and systems
- G 0.36 Identity theft
- G 0.38 Misuse of personal data
- G 0.39 Malicious software
- G 0.46 Loss of integrity of information requiring protection


## Protective measures




## ToDos/Ideas:
- implement DNS-01-challenge (I have no DNS which I can use)
- adjust certbot config further to enable usage of other/ public CAs (e.g. Lets Encrypt)
- also determinate the risks for the host system 1 (webserver)
