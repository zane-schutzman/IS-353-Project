# Research Cloud Providers

The company will use cloud services for email, its public website, and offsite backups. Engineering designs and financial information will stay on the local file server; the cloud will hold only backup copies, encrypted before they leave the network.

| Service Needed | Providers Compared | Purpose |
|---|---|---|
| Email and productivity | Microsoft 365, Google Workspace | Email, calendars, office apps, meetings |
| Public website | Squarespace, Wix | Hosting the public website |
| Backup storage | Backblaze B2, Amazon S3, Azure Blob, Google Cloud Storage | Offsite copy of server backups |

Prices are U.S. list prices as of September–October 2026.

## Email and Productivity

| Feature | Microsoft 365 | Google Workspace |
|---|---|---|
| Entry plan | Business Basic ($7/user/month) | Business Starter ($7/user/month) |
| Standard plan | Business Standard ($14/user/month) | Business Standard ($14/user/month) |
| Office apps | Desktop Word, Excel, PowerPoint on Standard and above | Web-based Docs, Sheets, Slides only |
| Cloud storage | 1 TB per user | 30 GB (Starter) or 2 TB (Standard) per user, pooled |
| Security upgrade | Business Premium ($22) | Business Plus ($22) |

**Recommendation: Microsoft 365.** Prices are the same, but only Microsoft includes the desktop Office apps that office staff need, and most business software is built for Microsoft Office. The 40 office staff get Business Standard and the 25 factory workers get Business Basic. Business Premium is available later for device management and stronger security.

## Public Website

A managed provider means the firewall does not need to allow inbound traffic to an internal web server. The provider also handles updates, uptime, and SSL certificates.

| Feature | Squarespace | Wix |
|---|---|---|
| Entry paid plan | Basic (about $16–19/month) | Light ($17/month) |
| Hosting, SSL, custom domain | Included | Included |
| Strengths | Professional templates, simple editing | More apps and customization |

**Recommendation: Squarespace.** The company needs a professional informational site, not an online store. Wix Light is about $24 a year cheaper, but Squarespace's templates and simpler editor make the site easier for non-specialists to keep up to date.

## Backup Storage

About 2 TB of data, stored as about 4 TB once older backup versions are kept.

| Provider | Price per TB/month | Notes |
|---|---|---|
| Backblaze B2 | $6.95 | Free downloads up to 3x stored data; Object Lock |
| Azure Blob (Hot) | About $18 | Download and request fees extra |
| Google Cloud Storage | About $20 | Download and request fees extra |
| Amazon S3 Standard | About $23 | Download and request fees extra |
| S3 Glacier (Deep Archive to Flexible Retrieval) | About $1–3.60 | Slow restores; retrieval fees |

**Recommendation: Backblaze B2.** It is the cheapest standard storage, a full restore stays within its free download allowance, and it works with most backup software. Object Lock keeps backups from being deleted or encrypted by ransomware during the retention period. Glacier costs less to store but is too slow and costly to restore from in an emergency.
