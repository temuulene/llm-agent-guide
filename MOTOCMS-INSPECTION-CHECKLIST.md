# MotoCMS Inspection Checklist

Use this checklist to separate what can be checked inside MotoCMS admin from what must be checked at hosting or server level.

## Part A: MotoCMS Admin Panel Checks

These are the items your brother can likely inspect first if he has admin access.

### Users And Access

- [ ] Review all admin users.
- [ ] Remove unknown or unused admin users.
- [ ] Check whether any roles or permissions changed unexpectedly.

### Global Code Areas

- [ ] Inspect header custom code.
- [ ] Inspect footer custom code.
- [ ] Inspect analytics snippets.
- [ ] Inspect tag manager containers or external tracking snippets.

### Content And Widgets

- [ ] Inspect custom HTML blocks.
- [ ] Inspect script widgets.
- [ ] Inspect popups and embedded content.
- [ ] Inspect forms and external form handlers.
- [ ] Inspect SEO fields for injected script or suspicious redirects.

### Media And Uploads

- [ ] Review recent uploads.
- [ ] Look for files with unusual names or extensions.
- [ ] Look for assets uploaded recently that nobody recognizes.

### What Counts As Suspicious In Admin

- [ ] Unknown JavaScript from unfamiliar domains.
- [ ] Hidden iframe embeds.
- [ ] Code that redirects only mobile, only certain countries, or only some referrers.
- [ ] Obfuscated or unreadable code.

## Part B: Hosting Or Server Checks

These checks usually require hosting panel, SFTP or FTP, database, or provider help.

### File System

- [ ] Review recently modified PHP files.
- [ ] Review recently modified JS files.
- [ ] Review template or include files.
- [ ] Look for unknown files in upload directories.
- [ ] Look for duplicated core files with strange names.

### Redirect And Execution Paths

- [ ] Check redirect rules.
- [ ] Check scheduled tasks or cron jobs.
- [ ] Check injected external resources loaded before page render.
- [ ] Check whether malicious code is inserted into shared includes.

### Database And Config

- [ ] Check for injected script values in configuration fields.
- [ ] Check for unknown database users if access allows.
- [ ] Check whether environment or configuration files changed recently.

### Provider Requests

- [ ] Ask for a malware scan.
- [ ] Ask for a list of changed files.
- [ ] Ask whether adjacent sites on the same account were affected.
- [ ] Ask whether outgoing redirects or malicious requests were observed.

## Part C: Decision Logic

Use this quick split:

- If the suspicious content is visible in MotoCMS custom code or widgets, start cleanup in admin.
- If the warning appears on the login page itself, assume the problem may be deeper than admin content.
- If suspicious redirects remain after admin cleanup, move immediately to hosting-level inspection.
- If nobody on the team has hosting access, escalate to whoever controls the hosting account or provider.

## Part D: Evidence To Save

- [ ] Screenshots of the warning.
- [ ] Search Console issue type and sample URLs.
- [ ] Names of suspicious admin users.
- [ ] List of suspicious domains loaded by the site.
- [ ] List of recently modified files from hosting.
- [ ] Timeline of changes made during cleanup.