# incident-rca-cli

CLI tool for structured Root Cause Analysis using the 5-Whys methodology.

## Overview

`incident-rca-cli` guides engineers and delivery managers through a structured RCA session interactively in the terminal. Once complete, it outputs a formatted Markdown report and a Jira-ready summary that can be pasted directly into a ticket or incident log.

Designed for teams that need consistent, auditable RCA documentation without the overhead of filling out long forms.

## Features

- 🔍 Interactive 5-Whys walkthrough via CLI prompts
- 📝 Auto-generates Markdown RCA report
- 🎫 Jira-formatted summary output (copy-paste ready)
- 🗃 Local history of past RCAs stored in JSON
- 🏷 Tag incidents by product, severity, and team

## Tech Stack

- **Language:** Python 3.10+
- **CLI framework:** Click
- **Output formats:** Markdown, plain text

## Installation

```bash
git clone https://github.com/penagomezluis0-sudo/incident-rca-cli.git
cd incident-rca-cli
pip install -r requirements.txt
```

## Usage

```bash
python rca.py start
```

You'll be prompted to enter:
1. Incident title and date
2. Product / system affected
3. Severity level
4. The 5 Whys (guided step by step)
5. Corrective actions and owner assignments

### Sample Output

```
## RCA Report — Login Service Outage
**Date:** 2025-03-14
**Severity:** P1
**Product:** EMS

### Root Cause
Expired SSL certificate not caught by monitoring due to alert misconfiguration.

### 5 Whys
1. Why did the service go down? → SSL certificate expired.
2. Why did the certificate expire? → No renewal reminder was set.
3. Why was no reminder set? → Certificate was added manually outside the standard provisioning process.
4. Why was it added manually? → The provisioning pipeline didn't support wildcard certs at the time.
5. Why wasn't the pipeline updated? → No ticket was created after the workaround was applied.

### Corrective Actions
- [ ] Add all manually provisioned certs to monitoring dashboard — @luis — due 2025-03-21
- [ ] Update provisioning pipeline to support wildcard certs — @devops — due 2025-04-01
```

## Roadmap

- [ ] Confluence page auto-publish
- [ ] Slack thread summary post
- [ ] Web UI wrapper

## License

MIT
