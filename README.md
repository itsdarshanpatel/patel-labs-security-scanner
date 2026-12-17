# WP Security Hardening Scanner

Free, read-only WordPress plugin that checks 24 common security weak spots and gives a 0-100 score with plain-language fixes.

**Download:** [wp-security-hardening-scanner.zip](./wp-security-hardening-scanner.zip) (click the file, then "Download raw file"). Then in WordPress go to Plugins, Add New, Upload Plugin.

## What it checks

- Core, plugin, theme and PHP versions, auto-updates
- HTTPS, debug mode, file editor, salts, default role, registration
- XML-RPC, "admin" username, number of administrators
- wp-config.php permissions, readme.html, PHP files hiding in uploads
- Core file integrity against the official checksums
- Security headers, public user list (REST and ?author=1), public debug.log, directory listing

## Safe by design

- Read-only: it never changes your site and stores nothing
- Runs only when an administrator presses the button (Tools, then the plugin's page)
- Every check is isolated, so one failing check cannot break the page
- Score from 0 to 100 plus a "Copy report" button to share with your developer or host

## Requirements

WordPress 5.8+, PHP 7.4+.

## Source

The plugin source is in this repository: main file, `includes/framework.php` (page, scoring, report) and `includes/checks.php` (the checks). License: GPLv2 or later.

Built by [Darshan Patel](https://itsdarshanpatel.com), WordPress developer.
