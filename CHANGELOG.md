## v1.8.36 (Windows server)

1.8.36 (server only, agent 0.5.64, no migration): an admin can go back to the Classic console template in Settings > Branding (before, an organization that picked another template stayed on it). Removing a custom sidebar colour and 'Use the theme's colours' now save too.

## v1.8.35 (Windows server)

1.8.35 (agent 0.5.64, migration 0253): console templates - ten ways to arrange the console (Classic stays the default; Technician workspace, Top menu, Rail and section menu, Operations wall (NOC), Friendly and roomy, Compact technician, Manager summary, App launcher, Split operations). An admin picks the organization's in Settings > Branding; each person can pick their own in the profile menu. Agent health: a laptop waking from sleep is no longer reported as 'can't reach the server', a computer leaves the banner as soon as its agent connects again, and the error lists every server address tried (private, public, installed). The console's top bar is solid (page titles no longer show through).

## v1.8.34 (Windows server)

1.8.34 (server only, agent stays 0.5.63, migration 0252): console redesign - a new sidebar with names (groups open one at a time, collapse to icons), a tiles home page (fleet health, patching, vulnerabilities, threats, devices online, app updates, open tickets, devices by system), 12 colour themes plus your own colours (Settings > Branding, with readability checks), and Light / Dark / Match computer per person. Every page follows the chosen colours and dark mode. Existing servers keep the default Brand Navy look until an admin picks another theme.

## v1.8.33 (Windows server)

1.8.33 (agent 0.5.63, migration 0251): agent watchdog - every Windows PC gets a small SYSTEM task that starts the agent service again if it stops (every 5 minutes, at start-up and after waking from sleep) and tells the server why the agent can't run or connect (stopped, won't start, program removed by security software, can't reach the server), even while the agent itself is down. All devices shows a banner of computers whose agent isn't working, each Windows device page has Agent health with the watchdog's history, admins get an 'agent not running' alert, and 'Reinstall agent program' puts back a removed agent file (checked by its SHA-256). The agent's own restart after an update now waits for the old process and retries the start, instead of a single try that could leave the service stopped.

## v1.8.32 (Windows server)

1.8.32 (server only, agent stays 0.5.62, no migration): duplicate invoices are caught across the whole organization - the same file uploaded at any location is refused with where it already is, the same invoice number from the same vendor added at another location must be confirmed before adding, and serial numbers already in the register at another location are flagged.

## v1.8.31 (Windows server)

1.8.31 (console only, agent stays 0.5.62, no migration): in the Asset Register whole-organization view the Invoices button always opens every invoice in the organization, whichever location it was uploaded at; uploads there ask which location keeps the invoice, and any invoice can be checked and added at its own location.

## v1.8.30 (Windows server)

1.8.30 (server and console only, agent stays 0.5.62, no migration): an invoice log - the Invoices panel now opens on all invoices and shows how many were uploaded, when and by whom, and when each was added to inventory, with search, upload-date filters, a list for all locations (Owners and Admins) and a CSV download.

## v1.8.29 (Windows server)

1.8.29 (agent 0.5.62, migrations 0249-0250): SNMPv3 next to SNMP v1/v2c for monitored network devices and Device Discovery scans (agent 0.5.62 needed). The Asset Register is now one register for the whole organization: an All locations view for Owners and Admins; computers from an invoice link to their PC in any location by themselves; entries follow their PC when it reports from another location; empty fields, serial numbers included, are filled from the agent; a PC (agent) column, agent coverage and Not seen 30+ days; each field shows where it came from; invoices bought for the whole organization are uploaded at one chosen location.

## v1.8.28 (Windows server)

1.8.28 (agent 0.5.61, migration 0248): Devices found by Device Discovery can be added to the Asset Register - an Add to register button on each row, or tick several and Add selected to register. A register entry with the same serial number, MAC address or name is linked instead of added twice. Automatic adding is a setting per location (Watch this network) and is OFF by default; Don't add keeps a device out. The agent now reads the serial number of printers, switches and routers over SNMP, and the asset page shows the device's network details. Fixes 1.8.27: saving a Scan or Port scan schedule always failed - it now only needs a scanning computer.

## v1.8.27 (Windows server)

1.8.27 (agent stays 0.5.60, migration 0247): Device Discovery is now its own page (menu Device Discovery): Scanning computers - add and remove the computers that scan each location's networks, one per network range, each showing its IP address, agent version, online state and last scan; scheduled scans run only from them, never from a random computer. Then Scan now, the schedule, network blocks, services and exposures and the devices found (with which computer saw each). SNMP monitoring moved to its own menu, Network devices (SNMP). Devices are also identified from the port scan (printer ports 9100/631, web server names, certificates), so printers show as printers even when an older agent did the discovery. AFTER UPDATING: open Device Discovery and add a scanning computer that stays on, on the network it scans.

## v1.8.26 (Windows server)

1.8.26 (agent 0.5.60, migrations 0243-0246): Network discovery now identifies printers, cameras, switches, access points, firewalls, UPS, NAS and other devices - by SNMP model, web page title, NetBIOS name and open ports - and shows Device and Type columns with type filters; devices on another subnet say MAC not visible instead of unknown MAC. DLP: classification levels with per-level actions, file labels, exact data match lists, and database discovery (SQL Server, MySQL, PostgreSQL) that shows which table, column and row holds personal data, with a row viewer and CSV export. Two-factor sign-in now says why a code was refused (wrong code, already used, phone clock off by N minutes) and no longer refuses every code after a clock jump.

## v1.8.25 (Windows server)

1.8.25 (server only, agent stays 0.5.59, no migration): Backup - Browse and restore no longer shows an error page (Cannot read properties of null) when it opens; you can again pick the drives, folders and files to restore. When the backup storage is full, refuses access or can't be reached, the computer and the console now say so in plain words (for example: the backup storage is full - free space on it, or choose other storage under Backup > Storage) instead of server answered 500 with a reference.

## v1.8.24 (Windows server)

1.8.24 (agent 0.5.59, no migration): The Windows agent now shows its publisher, product name, description, version and icon in File Properties, so security products and IT staff can identify it. Backup - a file the computer can't open (in use, or access denied) is now listed under Not backed up and the rest of the computer is still backed up; before, one such file made the whole backup fail with 0 files. Back up now no longer stays greyed out on Requested after a failed backup. Clean restore is renamed Recover from ransomware or a virus, with a line explaining when to use it.

## v1.8.23 (Windows server)

1.8.23 (agent 0.5.57, no migration): Backup no longer reports errors for Windows' own folders when a policy backs up a whole drive (for example D:\): System Volume Information, the Recycle Bin, Config.Msi, Recovery and the page, hibernation and swap files are skipped, so those backups finish as Completed instead of Partial.

## v1.8.22 (Windows server)

1.8.22 (agent 0.5.56, migrations 0227-0242): New Data Loss Prevention module (licence module data-loss-prevention): watch, warn or block sensitive data leaving computers by USB drives, CD/DVD, phones, cloud folders, printers and the clipboard, uploads and pasting in Chrome and Edge, email in Outlook (add-in) and files shared outside Microsoft 365; sent mail checked after sending (also shared mailboxes); text in pictures and scanned PDFs read; protected documents recognised by their wording; data at rest map with vault, delete or tell the person; incidents and DPDP breach records; evidence reports. A DLP or backup policy can now apply to the whole organization or to any mix of chosen locations and computers (existing backup policies are carried over unchanged - check Backup > Policies). The agent service restarts itself after a crash.

## v1.8.21 (Windows server)

1.8.21 (agent 0.5.55, migration 0226): A backup policy can now be given to one computer (Backup > Policies > Add a policy for one computer); it wins over the location's and the organization's policy. A backup cut short by a restart or shutdown now carries on where it stopped instead of reading every file again. On Windows the person at the computer sees a tray icon with the backup's progress while it runs, and a Backup section in the Software Portal; the policy setting Show backup progress on the computer (on by default) turns it off.

## v1.8.20 (Windows server)

1.8.20 (agent 0.5.54, migration 0225): Backup storage on a NAS can now sign in with a user name and password (Backup > Storage, Second copy, and a policy's LAN cache) instead of the server's or computers' own Windows account; the password is kept encrypted. The console shows the new Asset-Logic logo (tab icon, menu bar, sign-in page) when no organization logo is set.

## v1.8.19 (Windows server)

1.8.19 (agent 0.5.53, migrations 0203-0224): New Backup module (menu Backup; licence module endpoint-backup) - scheduled, incremental, encrypted backup of Windows, Mac and Linux computers to your own NAS/folder, S3 or Azure storage; policies for the whole organization or per location; restore to the same or another computer, download, self-service restore; locked (immutable) storage, recycle bin, second copy, LAN cache; suspicious-change (ransomware) alerts, malware scan and clean-point restore; automatic restore tests; Windows system images with bare-metal recovery (bin\\alrecover.exe, tools\\make-recovery-media.ps1); Microsoft 365 backup (mail, OneDrive, SharePoint, Teams files and chats/channel messages, Entra ID); search and legal hold; personal data scan (Aadhaar, PAN, cards and more, for DPDP) with review; erase from backups with a lasting record; reports. Nothing is backed up until storage and a policy are set under Backup.

## v1.8.18 (Windows server)

1.8.18 (agent 0.5.51, migration 0202): Threat alerts - 'Review threats' on a computer's page now opens only that computer's alerts (with Show all alerts), and the search box searches every alert, not just the newest 200 shown, including by the computer's current name. Kaspersky - alerts no longer show the threat name in quotes, and the extra nameless alert for the file that contains a threat is no longer raised (resolve any already raised by hand); with agent 0.5.51 the detection time is read correctly and Remove threats scans the file a threat was found in (also inside browser cache files). Names already stored are cleaned on update.

## v1.8.17 (Windows server)

1.8.17 (agent 0.5.50, no migration): Vulnerable apps that winget can't update now get a real fix. An old, renamed product - Adobe Reader 9, X, XI or DC - is planned as 'Replace with the current Adobe Acrobat Reader': the current Reader is installed for everyone and the old one removed once the new one is in place; fixes planned by hand earlier are upgraded when planned again, and automatic fixing runs it for High and Critical. The device page's Patches tab has a new 'Fixes for vulnerable software' section listing each vulnerable app's fix and status, with Run fix and Plan fixes for this computer. Java is not replaced automatically (licence and version dependencies).

## v1.8.16 (Windows server)

1.8.16 (agent 0.5.50, migration 0201): Software lists in Application Control - make named allow lists (people can start only the listed apps; the agent stops everything else they open) and block lists (the listed apps are stopped) from the apps installed across your locations, and apply a list to chosen locations or all of them in Audit or Enforce; editing a list updates every location using it. Whatever a list says, Windows, background services and system processes, drivers and the programs that come with them, runtimes, security software and the Asset-Logic agent are never stopped. Allow lists need agent 0.5.50 (computers get them once their agent has updated). HP and printer/scanner makers' tools are protected too. Start with Audit.

## v1.8.15 (Windows server)

1.8.15 (agent 0.5.49, migration 0200): Automatic fixing and app updates work again where Microsoft Defender blocked them - Defender took our PowerShell command line for malware (Trojan:Win32/LummaStealerClick, a false positive) and refused to start it ('powershell.exe: Access is denied'); the agent now runs every script from a protected file. Attempts that never ran no longer use up automatic fixing's three tries; Windows Update fixes say why they failed. Computers no longer flicker to Offline: heartbeats no longer reload every open device list, a computer counts as online for 45 s and the moment it reconnects, dead connections are noticed within a minute (keepalive), and the device list recovers by itself if its live connection drops. Kaspersky Endpoint Security / Next EDR Optimum: its detections become threat alerts, with Remove threats and scans through Kaspersky (its policy must allow local tasks). Install failures name the real cause (connection reset, checksum mismatch).

## v1.8.14 (Windows server)

1.8.14 (agent 0.5.48, no migration): act on threat alerts from the portal - Remove threats (Microsoft Defender on the computer, through the agent), Quick/Full scan, and Remove threat through the EDR the alert came from (SentinelOne remediates; Defender for Endpoint quarantines the alert's files or scans; technicians too). Console Back button and browser Back; a click on a page's background no longer closes it. CIS v7.1: OS (3.4) and software (3.5) patching checks agree - the agent's Windows updates are named, a location without computers is not applicable.

## v1.8.13 (Windows server)

1.8.13 (agent 0.5.47, migration 0199): CIS Controls v7.1 in Compliance for SOS (licence module cis-v71). Each location is checked against its implementation group (IG1 project locations, IG2 the National Office) and scored 0-5 like SOS's own workbook (rating = total / 5 x applicable); 64 sub-controls are measured from the agents' data, the rest scored by a person with comments, owner, review period and evidence files. Import SOS's workbook with its history since 2022, record dated assessments, export in the workbook's layout. Mail domains' SPF and DMARC are checked over public DNS.

## v1.8.12 (Windows server)

1.8.12 (agent 0.5.47): Much less traffic between computers and the server. Agents send their full inventory only when something changed (a tiny report otherwise, a full one at least daily), and their traffic is compressed. A new agent version reaches all computers over 12 hours instead of at once, and downloads compressed (about 19 MB instead of 36 MB); Update agent now still works at once. Also: an old copy of an app whose own uninstaller fails is removed when that is provably safe (VLC 0.9.8a). No database migration.

## v1.8.11 (Windows server)

1.8.11: Invoice units link to their PCs with complete details. A linked asset fills in host name, MAC, OS and site from the PC. Serial numbers compare without hyphens; likely misreads are suggested for a person to confirm. Each unit on an invoice shows its status, serial numbers can be typed or scanned on delivery, and a PC can be chosen by hand. A unit whose PC reports from another location can be moved there by an Owner or Admin. What the invoice said is kept, and PCs with less than was purchased are reported. A second invoice for a serial number is noted in its history (migration 0198; no agent change).

## v1.8.10 (Windows server)

1.8.10 (agent 0.5.46): Automatic fixing of critical and high vulnerabilities, per client or site (off until an Owner or Admin turns it on; migration 0197). Plan fixes much faster on large organizations. Fix & Verify shows finished fixes, explains itself, Plan fix on each vulnerability. Patch runs report vulnerabilities removed and still open. Findings no update can clear are marked. A browser updated but not relaunched waits instead of showing Fixed, with the relaunch prompt for automatic fixes. Patch Catalog redesigned: one compact list, added status, computers per app, bulk add, no duplicates. Lost SNMP polls and port scans are closed on reconnect.

## v1.8.9 (Windows server)

1.8.9 (agent 0.5.45): BitLocker organization setting with per-client on/off, OS disk encrypted first and unlocking automatically, auto-unlock turned on for data drives encrypted without it, block writing to unencrypted USB drives (migration 0196); Online/Offline device views and clickable Command Center counts; winget fixed when it can't start as SYSTEM (newest working copy, VCLibs on PATH, VC++ runtime; migration 0195); old per-user and machine-wide app copies removed after patching; 'Install the latest X for everyone' for apps winget can't update; Store/MSIX packages installed for all users; fleet patching catalog-script exit fix; multi-line Run script box.

## v1.8.8 (Windows server)

Reliability release (agent 0.5.44). Updates never leave the server down: setup waits for a slow PostgreSQL and starts every service again on any failure; the updater's rollback can't be blocked by a locked file and starts the services as a last resort. A failed winget update now shows as Failed with the reason (it was retried and reported as done); migration 0194 fixes the patch catalog scripts. Windows update and driver installs from the device page work (drivers were never found; KB searches were rejected by Windows Update), with a rescan afterwards and a new Hide button for drivers Windows keeps offering. Agent 0.5.44: script results survive a dropped connection (no more false 'Not finished'), and an old Add/Remove Programs entry no longer hides an updated app (old CVEs stayed open).

## v1.8.7 (Windows server)

DPDP (India Digital Personal Data Protection Act 2023 + Rules 2025) compliance module (licence module dpdp): record of processing, notices in English and Eighth Schedule languages, consent with a tamper-evident ledger and receipts, verified guardian consent for children, Fourth Schedule exemptions and Third Schedule classes from the Gazette text, rights requests and grievances, breaches with the 72-hour report, erasure with the Rule 8(3) one-year retention, policies, training, assessments, Government requests, Board matters, CSV import, evidence pack, and a public privacy page at /privacy/<slug> served through the console. Migration 0193. No agent change.

## v1.8.6 (Windows server)

1.8.6: Application Control - block apps chosen from the installed-software list on every Windows edition (agent 0.5.43 stops them; AppLocker too on Enterprise/Education); drivers, runtimes, Windows and security software can never be blocked. Windows updates leave the vulnerability count within minutes after fleet patching. Uploaded logos now show (browser blocked them). Application Control easier to find in the Security menu.

## v1.8.5 (Windows server)

1.8.5: clears the remaining false hardware changes from before 1.8.2 - USB drives with unusual names (General UDisk, VendorCo, Generic STORAGE DEVICE, Innostor, Seagate Basic, USB enclosures), drives plugged in and later removed, and Wi-Fi/Ethernet switches where the PC still has both adapters. Entries that could be real (a disk removed once, an adapter that is gone) stay for review. Agent unchanged (0.5.42).

## v1.8.4 (Windows server)

1.8.4 (agent 0.5.42): billing and invoicing are for the product owner only - customers never see billing, invoices or subscription plans, whatever their licence. VPN adapters (Cisco AnyConnect, FortiClient) are no longer reported as a PC's own network address (Wake-on-LAN now targets the real adapter). Device Placement warns when rules exist but no common place is chosen.

## v1.8.3 (Windows server)

1.8.3 (agent 0.5.41): agent deploys that keep working - the relay checks a computer is reachable before installing (clear reasons: offline, not in DNS, firewall, access denied); one row per computer, tried again by itself (offline computers every 30 min for 14 days), one-click Retry now; backup relays per domain connection and an alert when a relay goes offline; scripts lost when a relay reconnects are closed instead of staying 'Sent'; installs run in their own lane on the relay; Group Policy hint for laptops that keep not answering. Fixes pinned-certificate deploys.

## v1.8.2 (Windows server)

1.8.2 (agent 0.5.40): device geo location (Settings > Team > Device geo location: off by default, town from the network address, or precise Windows Location; Geo location column, device page with history and set-by-hand, Dashboard 'Where the devices are', 'device moved' alert). Hardware changes: no more false alerts for Wi-Fi/Ethernet MAC switching, randomized MACs or USB/external drives; existing false entries are acknowledged automatically with the reason.

## v1.8.1 (Windows server)

Choose what the console calls a client: Settings > Branding > "Call clients": Clients (default) or Locations.
- In Locations mode every console label says location (All locations, Add location, reports, pickers, headings), and the asset register's buildings/floors/rooms are called areas.
- The server says the same: error messages, alert emails, SMS, Teams and Slack messages, notification settings, custom-report columns, the inventory CSV heading and the AI assistant.
- Data, API fields and licences are unchanged; organizations that keep Clients see no change.
Agent stays 0.5.39.

## v1.8.0 (Windows server)

Security release (security roadmap 1-14), agent 0.5.39 for Windows, Linux and macOS.
- Security posture checks and score per device and client
- Microsoft Defender management, network isolation, EDR connectors (Defender for Endpoint, SentinelOne, CrowdStrike)
- Security alerts by email, SMS, Teams, Slack; SIEM forwarding (syslog CEF/JSON)
- Console IP allow-list, password re-check before remote sessions, scoped API tokens, agent tamper protection
- Vulnerability matching by product identity (CPE); Linux CVEs from distribution advisories
- CIS Level 1 baseline with fixes; NIST CSF 2.0, CIS v8, CERT-In, DPDP Act frameworks
- BitLocker enforcement (key kept first, resumes after restart)
- Unknown/unauthorized network device alerts and blocking; port, service and CVE scan of network devices
- Fix & Verify: vulnerability -> approved fix -> rescan confirms
- Just-in-time remote access approval; file transfer and clipboard per role
- Linux security parity; first macOS agent
- DLP finds Aadhaar and PAN (also in Word/Excel); Firefox history and extensions
- SaaS and AI-tool allow/block policy enforced in Chrome, Edge and Firefox
- SOC partner hand-off (separate licence module soc-partner)
Fixes: Linux agents no longer self-update with the Windows build; secret-key rotation now covers all encrypted columns.

## v1.7.4 (Windows server)

Agent 0.5.28: patch pushes and scripts you run can take longer than 2 minutes (patch pushes up to 60 minutes, scripts up to 30), and a script stopped at its limit now says so. Duplicate devices: a record whose agent never checked in is merged with the same computer, and all devices are checked for duplicates daily - press 'Merge duplicates now' (Settings > Device Placement) to clean up straight away.

## v1.7.3 (Windows server)

Fleet patching fix: installs now run in the background on each device (no more cut-off installs and 'exit status 1'), each update is tried even if another fails, and results are clearer - 'already up to date' is not a failure, restarts needed are shown, error codes are readable and Windows Update connection problems are named. Re-run any deployment that failed.

## v1.7.2 (Windows server)

AI assistant: ask questions about your devices, updates, vulnerabilities and tickets, and have tasks prepared for you to confirm (patch installs now or scheduled, scans, restart/lock/wake, move device, run script, placement rules, notification recipients, user roles, tickets). Common commands are answered instantly without AI. New setting 'AI stays on this server' keeps all AI on this server; the optional Asset-Logic AI pack (separate download) adds a private, on-server AI.

## v1.7.1 (Windows server)

Fleet patching: Patch Management lists every missing Windows and app update across a client or all clients; tick updates and install them on every device that needs them, now or at a scheduled time, with per-device progress and cancel. Vulnerability Assessment: 'Scan all devices' for a client or the whole organisation, in the background with progress. The navigation menu now opens beside the item clicked.

## v1.7.0 (Windows server)

Device Placement: rules (computer name, IP subnet, AD OU, domain, model, serial and more) move new devices from a common place to the right client and site on their first inventory report, with a preview and 'Run rules now'; devices can be moved between clients by hand. A re-installed or re-imaged machine is merged with its earlier record (history kept), so devices are never listed twice. Notifications: recipients choose events (device placed or unassigned, duplicate merged, hardware change, security alert) by email and/or SMS through Twilio or any HTTP SMS gateway (MSG91, TextLocal, ...), with a test button.

## v1.6.9 (Windows server)

Settings from the console instead of config files: Server Settings (email with test email, TLS mode, sign-up, device key rotation, trusted proxies, remote-desktop relay, NVD/HIBP/AI keys, update window, off-site backups) applied by the server with automatic rollback; Certificates page to install your own TLS certificate (.pfx or PEM) for browsers while agents keep the built-in one; Branding logo upload and a primary/highlight colour theme. Remote desktop: live picture with much lower delay through the gateway, and the page layout is restored after a session ends.

## v1.6.8 (Windows server)

Security hardening before the VAPT (another organisation's records answer 404; logout ends the session at once; stronger passwords; stricter console security headers) and the redesigned console: navigation rail with Ctrl+K search, device list with saved views and bulk actions, device health scores, a new home screen, device page summary with fixes, and a unified inbox.

## v1.6.7 (Windows server)

Fixes server updates failing (exit 5 / rollback did not complete): the gateway crashed when its service was stopped, Windows restarted it and it locked its own files during the update. Setup now also handles the older gateway safely.

## v1.6.6 (Windows server)

1.6.6: licences update themselves - the server picks up a re-issued licence from the vendor automatically (no file to replace), and an all-modules licence covers modules added later; only strong TLS ciphers (AES-GCM/ChaCha20) and no HTTP TRACE on every port (pre-VAPT hardening). Agent 0.5.27 unchanged.

## v1.6.5 (Windows server)

1.6.5: the server's services run as native Windows services (NSSM removed); the secret-encryption key can be changed with setup -RotateSecretKey; licences accept rotated vendor keys; a signed agent setup stays signed with its download settings; the device Backup tab refreshes running backups; the update notice only offers newer versions. Agent 0.5.27 unchanged.

## v1.6.4 (Windows server)

1.6.4: fixes 1.6.3, where the API refused requests passed on by the new single agent port (8443), so the console and agent update checks failed and the update rolled back. Agent 0.5.27 unchanged.

## v1.6.3 (Windows server)

1.6.3: agents need only one public port (8443); portal agent download is now a normal Windows setup wizard and tries the private then public address; security fixes (Batches 8-11: security alerts and incident register, per-organisation AI setting, credential rotation, enrolment and session hardening, supply-chain controls). Agent 0.5.27.

## v1.6.2 (Windows server)

The 'Confirm it's you' box now opens in the remote desktop window instead of behind it. Server addresses saved in the console are added to the server certificate automatically (no need to re-run setup).

## v1.6.1 (Windows server)

Fixes agents that went offline after moving to encrypted connections in 1.6.0 (they reconnect by themselves after this update; agent 0.5.26). Adds encrypted nightly backups with a recovery key and weekly restore tests, two-factor sign-in (required for Owners and Admins by default) with confirmation before sensitive actions, emailed password reset, safer session storage, SSO domain proof and account linking, per-service accounts and tighter firewall rules, and security updates (Go 1.26.9).

## v1.6.0 (Windows server)

Security and compliance release (ISO 27001 / GDPR remediation), plus editable server addresses.

- Encrypted connections: new installs are TLS-only; upgrades run plain and TLS side by side (new ports 8443/8444/9443/9444) and agents move to TLS by themselves.
- Server Addresses (Organization menu): set a private and a public address; agents try the private one first and fall back to the public one. No reinstall needed.
- Agent 0.5.25: signed updates only, locked-down agent folders, server certificate pinning, private/public address fallback.
- Accounts: new and reset users must change their password; login lockout per email and IP; site-level access enforced across all data; SCIM can't remove Owners.
- Audit log is append-only with a tamper-evident hash chain; file transfers and commands are audited.
- Device erase, data retention and per-user data export (GDPR).
- Backups and session recordings are encrypted at rest.
- DLP scanning is now opt-in.
- HTTP hardening: request size limits, timeouts, security headers, console Content-Security-Policy, outbound request guard.

## v1.5.14 (Windows server)

Remote desktop overhaul (agent 0.5.21): sharp capture on scaled laptop displays, visible remote cursor, faster/lighter streaming, UAC prompts and lock screen visible, Ctrl+Alt+Del and Send keys menu, full screen, H.264 video on direct connections, recordings play at correct speed.

## v1.5.13 (Windows server)

Remote desktop: eliminates minutes-behind lag by dropping stale frames on slow links (agent 0.5.20). Clicks/cursor now track correctly once a device updates to 0.5.20.

## v1.5.12 (Windows server)

Remote support: clicks now land precisely, including on multi-monitor machines (agent 0.5.19). Earlier fixes (letterbox click mapping, normal cursor, agent download) carry forward.

## v1.5.11 (Windows server)

Remote support: clicks now land correctly on a letterboxed remote screen, and the pointer is the normal arrow instead of a crosshair. Console: open panels no longer let the page behind show through the top bar.

## v1.5.10 (Windows server)

Fixes agent downloads returning 404 on native servers: the version-less agent name now serves the current release, so relay, Group Policy and Intune installs work again.

## v1.5.9 (Windows server)

Deploy installer reports failures from the target computer; device action history paged (10 per page) with search and status filter; search and paging on every console list; AD Domain Deploy 'Install now' for chosen computers.

## v1.5.8 (Windows server)

Agent install without WinRM: relay push now falls back from WinRM to WMI over DCOM to Task Scheduler over SMB; new Group Policy install option for domains (startup script, no inbound ports or admin credential needed).

## v1.5.7 (Windows server)

Domain Deploy fix: computers no longer stuck at Deploy Queued - real deploy status tracking, no duplicate re-queuing, batched deploys (5 at a time, follow-up sync every 10 min), stale backlog cleared on upgrade, live status and failure reason per computer; agent 0.5.18 runs scripts without blocking syncs and connection tests.

## v1.5.6 (Windows server)

Cloud Directory connector (Microsoft Entra ID device discovery + optional Intune agent deployment); Domain connection test limited to 1 minute with a Stop test button; agent 0.5.17 (shorter LDAP timeouts).

## v1.5.5 (Windows server)

Server 1.5.5 with agent 0.5.16. Domain Deploy (AD): the WMI deploy-credential list now loads when the screen opens (it was empty until the Deploy screen had been visited); relay and credential pickers show only the selected client's items; malformed OU paths (e.g. 'OU-IT' instead of 'OU=IT') are rejected before testing with the bad part named.

## v1.5.4 (Windows server)

Domain Deploy (AD): only ACTIVE computer accounts get the agent - computers with no domain sign-in within the configured window (default 30 days) and disabled accounts are listed as Skipped and never deployed or added to inventory; a computer that signs in again is deployed on the next sync. Connection test shows active/inactive/disabled counts per OU; computers list shows activity, last sign-in and OS. Agent 0.5.15.

## v1.5.3 (Windows server)

Domain Deploy (AD): connection tests and syncs can no longer hang - every LDAP step is time-limited and runs without blocking the relay's other commands; a test with no result now says whether the relay never picked it up or got stuck. Agent 0.5.14.

## v1.5.2 (Windows server)

Domain Deploy (AD): Test connection before linking (bind + every OU checked, per-OU computer counts; nothing syncs or deploys until the test passes), Edit and Remove for linked domains (fixes the remove error), clearer LDAPS hostname guidance. Check for updates in the profile menu; servers now check hourly. Agent 0.5.13.

## v1.5.1 (Windows server)

Fixes: modules added after the original license (Domain Deploy / AD sync, Autonomous Remediation) now show in the console; no more false 'gateway unreachable' banner after an update on Windows servers.

## v1.5.0 (Windows server)

Security hardening: login lockout, 15-minute sessions with automatic renewal and real sign-out, one-time enrollment/credential tokens can't be reused, safer handling of remote command inputs (JIT admin, browser policy, self-service portal, zero-trust relay). Browser policy now keeps existing Group Policy entries. A replaced license file is picked up within a minute. Deploy page shows Active Directory domain deploy. Agent 0.5.11.

## v1.4.9

Fix agent-releases Docker volume (bind mount, not named volume); auto-create default Client at signup; fix .dockerignore build-context bloat; add real Active Directory domain sync; bundle self-hosted AI (Ollama) into docker-compose.

## v1.4.8

v1.4.8: Console redesigned to match the Spark Admin template (dark sidebar, lime accent, new card/table/button/badge system). Apply Update now shows real progress (spinner, live polling) and a post-update health check confirming api/database/gateway are all responding, with a specific warning naming what failed if not. Fixed the version-checker getting stuck for hours after a failed startup attempt - now retries every 2 minutes until it succeeds.

## v1.4.7

v1.4.7: Fix vulnerability false positives (NVD keyword-search matches with no version range now file as Unconfirmed instead of Open forever, retroactive migration included) and add missing delete confirmations across 7 console actions (assets, maintenance log, custom fields, vendors, contracts, branding domain, SSO config, SCIM group mappings).

## v1.4.6

SECURITY: local admin passwords were being stored and displayed in plaintext in the Run Script command history - fixed going forward and retroactively (existing exposed passwords in the database are now scrubbed). Also: device online/offline status is now computed server-side (fixes a real clock-skew bug that silently disabled Wake-on-LAN, Run Script, and on-demand Backup), a Details button on the Devices list, a one-click Add to Asset Register action, a disposed-asset badge fix, and Audit Log filters now support partial matches.

## v1.4.4

Fixed a real stale-session gap (a reopened tab could fail silently for up to an hour) and Billing now shows real license status for on-prem customers instead of a subscription prompt.

## v1.4.3

Asset Register rebuilt to full ICTMIS feature parity: stat cards, filters, a complete add/edit form (~45 fields), and a tabbed detail view (Overview/History/Maintenance/Audit) with assign, physical verification, and lifecycle/operational status tracking.

## v1.4.2

Added opt-in LICENSE_SYNC_URL background license sync: an on-prem server can now automatically pick up license changes from a vendor-controlled URL, with no manual file handoff needed.

## v1.4.1

Fixes a real bug where the 'update available' banner (and its Apply Update button) rendered hidden behind the Dashboard landing page, making it invisible and unclickable for anyone whose console opens to the Dashboard on login.

## v1.4.0

Real IT Asset Management: fleet-wide Patch Management and Software Inventory pages, Vulnerability Assessment promoted to primary navigation, plus a genuinely new Asset Register, Vendor & Contract tracking, and Reuse & Disposal workflow. Also fixes a significant client-side bug where every DELETE action across the whole product silently failed to show as successful even though it had actually worked.

## v1.3.0

One-click 'Apply Update' now genuinely applies database migrations too, not just code - migrate is now a real, versioned, Watchtower-managed image (with a real code-level safety net in api/gateway so they never serve traffic against a stale schema). No more manual server access needed for a release that adds a migration.

## v1.2.0

General network discovery: find plain workstations/servers on a scanned subnet (not just SNMP infrastructure), automatic recognition of already-managed devices, Guest/Unauthorized/Known classification, one-click Deploy agent from discovery results.

## v1.1.0

Real one-click "Apply Update" (Watchtower-based, images now pulled from ghcr.io/logicalthiker instead of tarball-only); new console Dashboard landing page + grouped top nav; fixed a real on-prem packaging gap (missing CORS_ALLOWED_ORIGIN broke signup/login on every fresh deployment); renamed the confusing "Licenses" button to "Software Licenses"; fixed a real agent bug where a slow inventory cycle could starve heartbeats and make a connected device appear offline (agent v0.3.3).

## v1.0.0

First real server release with the release-check mechanism itself, plus reusable enrollment keys and download-from-portal agent installers.

