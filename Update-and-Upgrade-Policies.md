🛡️ Linux Security Updates & Patch Management Guide

Keeping your Linux system updated is essential for maintaining security, stability, and protection against newly discovered vulnerabilities. This guide summarizes how updates work across Debian-based, RedHat-based, and enterprise distributions — and why kernel and automatic updates matter.

🔄 Updating Debian-Based Distributions (Ubuntu, Debian)

Use the following commands:

sudo apt update

Downloads package information from configured repositories.

sudo apt upgrade


Installs available upgrades for all installed packages.

🔄 Updating RedHat-Based Distributions (RHEL, CentOS, Fedora)
Newer versions (RHEL 8+, Fedora):
sudo dnf update

Older versions (RHEL 7, CentOS 7):
sudo yum update

📅 Choosing Long-Support Distributions

For production systems, long-term update availability is critical.

🐧 Ubuntu LTS Releases

Ubuntu releases a Long Term Support (LTS) version every two years.

Examples:

18.04

20.04

22.04

LTS Support Duration:

5 years of free security updates

+5 years with paid Extended Security Maintenance (ESM)

Example:

Ubuntu 14.04 (released 2014):

Free updates ended: April 2019

After that, updates require Ubuntu Pro/ESM

In unsupported systems:

apt update may show large pending updates requiring a subscription.

🎩 Red Hat Enterprise Linux (RHEL) Support Lifecycle

RHEL 8 and 9 offer 12 years of support, divided into phases:

1. Full Support — 5 years

Active feature improvements, bug fixes, security patches

2. Maintenance Support — 5 years

Security fixes, limited bug fixes

3. Extended Life Phase — 2 years

Critical fixes only

Example — RHEL 9:

Released: May 18, 2022

Full support until May 31, 2027

Maintenance support until May 31, 2032

For details: Red Hat Enterprise Linux Life Cycle documentation.

🧬 Kernel Updates Matter (Dirty COW Example)

Updating software alone isn’t enough — the kernel must also be patched.

⚠️ Dirty COW Vulnerability (CVE-2016-5195)

Found in 2016

Affected all kernels from 2.6.22 onward

Allowed attackers to gain root privileges via a race condition

Patched in most major distributions

Still dangerous for systems that haven't installed updates

Lesson: Always update the kernel, not just packages.

🔧 Automatic Updates

Once you’re running a supported distribution, ensure updates are applied promptly.

Best Practices:

Monitor security advisories & vulnerability announcements

Enable automatic updates when appropriate (safe in stability-focused distros)

For Ubuntu:

Use unattended-upgrades

For RHEL/Fedora:

Use dnf-automatic or Red Hat Insights automation

<html>
<body>
<!--StartFragment--><html><head></head><body>
Task | Debian/Ubuntu | RHEL 7 | RHEL 8/9 | Notes
-- | -- | -- | -- | --
Update packages | apt update && apt upgrade | yum update | dnf update | Regular patching
Kernel updates | Included in updates | Included | Included | Essential for security
Long-term support | 5 + 5 yrs | 10 yrs | 12 yrs | Pick LTS for production
Auto-updates | unattended-upgrades | yum-cron | dnf-automatic | Recommended

</body></html><!--EndFragment-->
</body>
</html>