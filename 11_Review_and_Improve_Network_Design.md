# Review and Improve Network Design

## Overview

When reviewing the network design and security controls, we found a few ways to make our system even stronger. By combining hybrid cloud services with AI powered security tools, we can add an extra layer of smart protection to our offices, factories, and servers, all without making the network harder to use.

## Hybrid Cloud Integration

We can keep our most sensitive company secrets (engineering designs, financial records, etc.) on our physical local file server and local backup NAS. However, we can use a hybrid cloud setup, by mixing local servers with cloud tools, to improve security and reliability.

- **Smart Login Protection**:
  - by connecting our office network to Microsoft 365's cloud security tools, the system can check every employee login for red flags (logging in from a strange location, using a leaked password, etc.) and block them before they reach company data.
- **Cloud Backup Monitoring**: 
  - we will continue sending encrypted backups each night to Backblaze B2 with Object Lock (which will stop hackers from deleting our backups), while using cloud dashboards to automatically check that every backup finishes without any errors.

## AI-Powered Detection and Prevention (IDPS / SIEM)

Our current firewalls and logs are great for blocking out known threats, but hackers are always coming up with new ways to attack. To keep up, we will add an AI powered monitoring and threat-blocking system (known as a SIEM or XDR) to our management subnet.

- **Learning Normal Habits**:
  - the AI watches daily traffic across our switches, firewall, and servers to learn what normal daily activity looks like for our business.
- **Instant Threat Blocking**: 
  - if something unusual happens, such as a computer suddenly trying to encrypt thousands of files (ransomware) or the security cameras trying to send video to an unknown outside website, the AI will spot the strange behavior immediately and can automatically cut off that device from the network before the attack is able to spread.

## Securing Factory Machinery with AI

Our risk assessment showed that a ransomware attack on the factory network is one of our biggest dangers because it could shut down production. Because factory equipment works differently than office computers, we can use specialized AI tools to protect it.

- **Watching Machine Traffic**:
  - factory conveyor belts and machines follow strict, repetitive routines. An AI traffic monitor learns these exact routines and will immediately alert IT staff if an unauthorized device tries to send commands to factory machinery.
- **Smarter Software Updates**:
  - AI vulnerability tools can scan our specific factory hardware and software lists against daily global threat reports. It can then tell our IT team which updates need to be installed right away to block active hacker tools.

## Summary of Improvements

Adding hybrid cloud features and AI-powered security will upgrade our network from passive defense to active protection

- **Hybrid Cloud**: keeps sensitive intellectual property local while using cloud intelligence fro safer logins and reliable offside backups
- **AI Detection and Prevention**: learns normal network behavior to spot and automatically block new threats across every VLAN
- **Factory Protection**: guards automated machinery against unauthorized commands and ransomware shutdowns
