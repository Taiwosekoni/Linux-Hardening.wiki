<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here is your content formatted cleanly and professionally as a <strong>GitHub README-style Markdown document</strong> — ready to paste into a <code inline="">README.md</code>.</p>
<hr>
<h1>🛡️ Reducing System Attack Surface (Security Hardening Guide)</h1>
<p>Every piece of software installed on a system increases the number of potential vulnerabilities.<br>
Minimizing installed packages, disabling unnecessary services, and using secure protocols greatly reduces the overall <strong>attack surface</strong>.</p>
<p>This guide outlines the key practices to harden your system and lower risk exposure.</p>
<hr>
<h2>🔌 1. Disable Unnecessary Services</h2>
<p>One of the easiest ways to improve security is to <strong>remove or disable unneeded services and packages</strong>.</p>
<h3>Why?</h3>
<ul>
<li>
<p>Every installed package introduces potential vulnerabilities.</p>
</li>
<li>
<p>Vulnerabilities may be discovered long after installation.</p>
</li>
<li>
<p>Minimizing software minimizes risk.</p>
</li>
</ul>
<h3>Best Practices:</h3>
<ul>
<li>
<p>Do <strong>not</strong> install software you don't need.</p>
</li>
<li>
<p>Remove packages you no longer use.</p>
</li>
<li>
<p>If removal is not possible, <strong>disable the service</strong> entirely.</p>
</li>
</ul>
<p>📌 <strong>Example:</strong><br>
If you do not need a web server:</p>
<ul>
<li>
<p>Do not install Apache/Nginx.</p>
</li>
<li>
<p>If installed previously, uninstall it or disable its service.</p>
</li>
</ul>
<hr>
<h2>🔒 2. Block Unneeded Network Ports</h2>
<p>Once unneeded services are removed or disabled, configure your <strong>firewall</strong> to block unnecessary ports.</p>
<h3>Why?</h3>
<ul>
<li>
<p>Services run on network ports (e.g., 80, 443, 22).</p>
</li>
<li>
<p>If an attacker reactivates a disabled service, the firewall still blocks access.</p>
</li>
<li>
<p>Limiting open ports reduces remote attack vectors.</p>
</li>
</ul>
<h3>Best Practices:</h3>
<ul>
<li>
<p>If you’re not running a web server, <strong>block ports 80 and 443</strong>.</p>
</li>
<li>
<p>Only allow required ports (e.g., 22 for SSH).</p>
</li>
<li>
<p>Use firewall tools like:</p>
<ul>
<li>
<p><code inline="">ufw</code> (Ubuntu)</p>
</li>
<li>
<p><code inline="">firewalld</code> (RHEL/CentOS)</p>
</li>
<li>
<p><code inline="">iptables</code> (manual control)</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>🧵 3. Avoid Legacy Protocols</h2>
<p>Older protocols like <strong>Telnet</strong> and <strong>TFTP</strong> are insecure and should be avoided.</p>
<h3>Insecure Legacy Protocols:</h3>
<ul>
<li>
<p><strong>Telnet</strong> → Sends credentials in plaintext</p>
</li>
<li>
<p><strong>TFTP</strong> → No authentication, no encryption</p>
</li>
</ul>
<h3>Secure Alternatives:</h3>

Legacy Protocol | Secure Replacement
-- | --
Telnet | SSH (Secure Shell)
TFTP | SFTP / SCP


<hr>
<p>If you'd like, I can format this as:</p>
<ul>
<li>
<p>📄 A PDF</p>
</li>
<li>
<p>📘 A two-column cheat sheet</p>
</li>
<li>
<p>🖼️ A graphic or diagram-based version</p>
</li>
<li>
<p>🛠️ A security hardening checklist template</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>