# One-Page Unsafe Site Incident Checklist

Use this when a MotoCMS site is flagged by Google Safe Browsing or Search Console as unsafe.

## Stop And Reframe

- [ ] Treat the issue as a security incident, not a normal website edit.
- [ ] Notify the organization immediately.
- [ ] Start a written incident log with time, action, and result.

## First 15 Minutes

- [ ] Confirm the exact affected site and URLs.
- [ ] Check whether the warning appears on the homepage, admin login page, or both.
- [ ] Open Search Console Security Issues if available.
- [ ] Capture screenshots of warnings and sample URLs.

## First 60 Minutes

- [ ] Confirm who has access to MotoCMS admin.
- [ ] Confirm who has access to hosting control panel.
- [ ] Confirm who has access to SFTP or FTP.
- [ ] Confirm who has access to the database.
- [ ] Confirm who has access to the registrar and DNS.
- [ ] Confirm who has access to Search Console.
- [ ] Take a full backup or hosting snapshot before cleanup.

## Credential Safety

- [ ] Rotate MotoCMS admin passwords.
- [ ] Rotate hosting passwords.
- [ ] Rotate SFTP or FTP passwords.
- [ ] Rotate database passwords if possible.
- [ ] Rotate registrar and recovery email passwords.
- [ ] Enable two-factor authentication where possible.

## Critical Warning

- [ ] If the browser warning appears on the MotoCMS admin login page itself, do not casually enter credentials there from a normal machine and browser until password rotation and hosting-level inspection are underway.

## Search Console Actions

- [ ] Record the security issue type.
- [ ] Record sample affected URLs.
- [ ] Record the date Google detected the issue.
- [ ] Check whether more than one issue is listed.

## MotoCMS Admin Checks

- [ ] Review admin users and roles.
- [ ] Check header and footer custom code.
- [ ] Check analytics and tag manager snippets.
- [ ] Check custom HTML, script widgets, popups, and embeds.
- [ ] Check uploaded files and unusual media assets.

## Hosting Or File-Level Checks

- [ ] Ask the hosting provider for a malware scan.
- [ ] Ask for a list of recently modified files.
- [ ] Check for hidden redirects, obfuscated JavaScript, unfamiliar PHP files, or injected iframes.
- [ ] Check whether other sites on the same hosting account are affected.

## Before Requesting Google Review

- [ ] Confirm all listed security issues are fixed.
- [ ] Confirm harmful redirects are gone.
- [ ] Confirm suspicious users are removed.
- [ ] Confirm malicious files or scripts are removed.
- [ ] Confirm software and integrations are updated.
- [ ] Document exactly what was fixed.

## Final Review Request Notes

- [ ] Describe what the issue was.
- [ ] Describe what you changed to fix it.
- [ ] Describe the final state after cleanup.

## Do Not Do These Things

- [ ] Do not assume the warning is false just because it appears only from one country or browser.
- [ ] Do not request Google review before the cleanup is actually complete.
- [ ] Do not assume MotoCMS admin access alone is enough.
- [ ] Do not paste credentials or sensitive logs into public AI tools.