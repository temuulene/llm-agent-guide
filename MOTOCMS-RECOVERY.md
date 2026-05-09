# MotoCMS Unsafe Site Recovery Playbook

This playbook is for the situation where a MotoCMS site is flagged by Google Safe Browsing or Search Console as unsafe, especially when the issue says the site sends visitors to harmful websites.

That usually means you are dealing with a compromise, not just a broken page.

## What the warning most likely means

When Safe Browsing says a site sends visitors to harmful websites, the common patterns are:

- a malicious redirect
- an injected external JavaScript file
- an iframe or embedded resource loading from a bad domain
- hacked server files
- compromised admin or hosting credentials

Important:
Google states that browser warnings may vary by browsing context. The Security Issues report in Search Console should be treated as the source of truth when you verify the problem and when you request review later.

## First 2 Hours: Immediate Actions

### 1. Treat it as a security incident

- Notify the organization immediately.
- Stop framing it as a normal website editing task.
- Keep a written incident log with time, action, and result.

### 2. Confirm all required access

You need to know who controls:

- MotoCMS admin
- hosting control panel
- SFTP or FTP
- database access
- domain registrar
- DNS
- Google Search Console
- analytics and tag manager tools

If your brother only has MotoCMS admin access, that is helpful, but it may not be enough to fully clean the site.

If the Safe Browsing warning appears on the MotoCMS admin login page itself, treat credential entry as risky until you have rotated passwords and started hosting-level investigation.

### 3. Take backups before changing anything

- Take a full site backup or hosting snapshot.
- Export the database if possible.
- Save copies of suspicious pages or scripts for investigation.

Warning:
Do not assume the backup is clean. A backup is a safety copy, not proof of a clean state.

### 4. Change credentials

Immediately rotate passwords for:

- MotoCMS admin users
- hosting accounts
- SFTP or FTP users
- database users
- registrar account
- admin email accounts connected to recovery flows

If the platform allows two-factor authentication, enable it.

## What to Check in Google First

### 1. Search Console Security Issues

Open the Security Issues report in Search Console and record:

- the issue category
- any sample URLs
- the date detected
- whether multiple issues are listed

Do not rely only on whether you can reproduce the warning from one country or one browser.

### 2. URL Inspection

Use URL Inspection on:

- the homepage
- the admin login page if relevant
- any URL listed in Security Issues

### 3. Safe Browsing status page

Use the public Safe Browsing status check as a quick signal, but Search Console is the stronger owner tool once you have access.

## What to Check in MotoCMS First

MotoCMS admin is a good place for fast triage.
Look for anything recently added, unfamiliar, or unnecessary.

Check these areas first:

- unknown admin users or suspicious user changes
- custom code in headers or footers
- analytics snippets that load external scripts
- HTML widgets, embeds, popups, or third-party blocks
- SEO fields that contain strange scripts or redirects
- uploaded files or media assets with suspicious names

If the site recently started redirecting only in some countries or devices, suspect injected third-party script or conditional redirect logic.

## What to Check at Hosting or File Level

This is the part that often matters most.
Ask whoever has hosting or SFTP access to inspect:

- recently modified PHP, JS, HTML, or template files
- hidden iframes or obfuscated JavaScript
- unfamiliar redirect rules
- scheduled jobs or cron tasks
- unknown files in upload directories
- injected code in common includes or shared template files

Ask the hosting provider to:

- scan the account for malware
- provide a list of changed files
- confirm whether other sites on the same account were affected

## Cleanup Strategy

Use the smallest reliable path.

### Option A: Clean manually

Use this only if you can clearly identify the malicious code and you trust the scope.

- remove malicious scripts and redirects
- remove suspicious admin users
- delete harmful uploads or injected widgets
- update MotoCMS core, theme, and extensions if updates exist

### Option B: Restore from a known-clean backup

Use this if you have a backup from before the compromise and you trust it.

- restore files and database from the clean point
- then still rotate credentials and update software
- then compare with current suspicious files so you understand the entry point

### Option C: Rebuild critical site files

Use this if you cannot trust the current files or the backups.

- reinstall clean MotoCMS files if available
- migrate clean content only
- re-add integrations carefully one by one

## Before Requesting Review

Do not request review too early.

Before clicking Request Review in Search Console, confirm:

- all listed security issues are fixed
- harmful redirects are gone
- suspicious users are removed
- passwords are rotated
- software and integrations are updated
- hosting-level malicious files are removed
- you have tested affected URLs again

Google says the review request should explain:

- what the issue was
- what you changed to fix it
- what the final outcome was

## Practical 24-Hour Plan

### First 4 hours

- notify the organization
- gather access
- take snapshots and backups
- rotate passwords
- inspect Search Console and sample URLs

### Hours 4 to 12

- inspect MotoCMS admin for injected code and unknown users
- inspect hosting files and recent modifications
- ask provider for malware scan and changed-file list
- remove or isolate the malicious code path

### Hours 12 to 24

- retest the site
- verify Search Console again
- document the cleanup
- request review only if the site is truly cleaned

## What AI Can Help With Safely

AI is useful here, but not for secrets.

Safe uses:

- turn the cleanup into a checklist
- draft a manager update
- rewrite technical findings in plain English
- prepare a message to the hosting provider
- turn raw incident notes into a timeline

Do not paste:

- credentials
- raw confidential logs
- full sensitive configuration files
- personal data

## Manager Update Template

Use something like this:

> We identified that the website is currently flagged by Google Safe Browsing because it appears to redirect visitors to harmful content. We are treating this as a security incident, not a normal content issue. We are currently reviewing Search Console findings, rotating credentials, checking MotoCMS admin and hosting files, and working to remove the malicious code path before requesting a Google review.

## Key Reality Check

The most important point is this:

MotoCMS admin access is valuable, but if the compromise is in hosting files, server rules, or injected scripts outside the editor, admin access alone will not fully solve the problem.

If needed, your brother should act as the organized coordinator of the cleanup even if the hosting provider or another technical person has to perform part of the file-level remediation.