📘 Linux Log File Reference & Useful Commands

Most Linux log files are stored in /var/log. These logs are critical for system monitoring, threat detection, troubleshooting, and security analysis.

📂 Key Log Files in /var/log
System & General Logs

/var/log/messages
General system log (common on many distributions)

Authentication Logs

/var/log/auth.log
Authentication attempts (Debian/Ubuntu-based systems)

/var/log/secure
Authentication attempts (Red Hat / CentOS / Fedora-based systems)

User Login/Logout Tracking

/var/log/utmp
Tracks users currently logged in

/var/log/wtmp
Tracks all login and logout events (historical logins)

Kernel & Boot Logs

/var/log/kern.log
Kernel messages

/var/log/boot.log