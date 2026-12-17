=== WP Security Hardening Scanner ===
Contributors: itsdarshanpatel
Tags: security, hardening, scanner, audit, site health
Requires at least: 5.8
Tested up to: 6.8
Requires PHP: 7.4
Stable tag: 1.0.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Free, read-only security hardening scanner for WordPress. Checks 24 common weak spots and gives a score with plain-language fixes. No data leaves your site.

== Description ==

A read-only scan of common WordPress security weaknesses. It changes nothing on your site.

Open **Tools &rarr; Security Scanner** and press "Run the scan". You get a score from 0 to 100, every finding in plain language, and a short fix for each problem. Use "Copy report" to share the result with your developer or host.

* Read-only: nothing is changed, nothing is stored.
* No tracking, no external service for scoring, no upsells.
* Runs only when an administrator presses the button.

Built by [Darshan Patel](https://itsdarshanpatel.com), WordPress developer.

== Installation ==

1. Upload the plugin folder to `/wp-content/plugins/`, or install the zip from Plugins &rarr; Add New &rarr; Upload.
2. Activate the plugin.
3. Go to Tools &rarr; Security Scanner and run the scan.

== Frequently Asked Questions ==

= Does it change my site? =
No. Every check only reads information.

= Does it send data anywhere? =
No scan results leave your site. The security scanner compares core files with checksums fetched from api.wordpress.org; the other plugins only request your own pages from your own server.

= Who can run it? =
Administrators (the manage_options capability).

== Changelog ==

= 1.0.0 =
* First release.
