---
title: Privacy Policy - DepRisk for Jira
---
# Privacy Policy: DepRisk for Jira

Last updated: 5 December 2026

DepRisk for Jira ("the app") is an Atlassian Forge app built by Paritosh Khubchandani.

## What the app processes
- The dependency file text (for example requirements.txt, package-lock.json or poetry.lock) that a user pastes into the app, or that a Rovo agent conversation passes to it.
- The Jira project key of the project the app is used in.

## Where the data goes
- **OSV.dev.** To look up vulnerabilities, the app sends package names, versions and ecosystem names (not the whole file, and nothing that identifies a person) to the public API at api.osv.dev. This is the only external service the app contacts.
- **Forge storage.** The latest scan result for each project (package names, versions, advisory IDs, scores) is saved in Forge storage, which belongs to the Atlassian site where the app is installed. It stays within Atlassian's infrastructure.
- **Jira.** When a user asks the app to create issues, it creates Jira issues in that user's own site using the user's permissions.

## What the app does not do
- It does not collect, store or share personal data.
- It does not send data to the developer or to any third party other than api.osv.dev as described above.
- It does not use analytics or advertising.

## Deleting data
Uninstalling the app removes its Forge storage from the site. Jira issues the app created remain in Jira and can be deleted by site admins in the usual way.

## Contact
Questions: paritoshkhubchandani2@gmail.com
