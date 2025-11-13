<html>
<body>
<!--StartFragment--><h1 data-start="169" data-end="203">LUKS Disk Encryption Overview</h1>
<p data-start="205" data-end="442">Encryption ensures that data remains unreadable without the correct decryption key. If an attacker gains full physical access to your laptop (such as by stealing it), a disk full of encrypted data should be as useless as a destroyed one.</p>
<p data-start="444" data-end="620">Most modern Linux distributions include <strong data-start="484" data-end="518">LUKS (Linux Unified Key Setup)</strong> for disk encryption. This document explains how LUKS works and how to set it up via the command line.</p>
<hr data-start="622" data-end="625">
<h2 data-start="627" data-end="649">🧩 LUKS Disk Layout</h2>
<p data-start="651" data-end="719">A LUKS-encrypted disk partition consists of the following structure:</p>
<pre class="overflow-visible!" data-start="721" data-end="790"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>| </span><span><span class="hljs-selector-tag">LUKS</span></span><span> </span><span><span class="hljs-selector-tag">Partition</span></span><span> </span><span><span class="hljs-selector-tag">Header</span></span><span> | </span><span><span class="hljs-selector-tag">KM1</span></span><span> | </span><span><span class="hljs-selector-tag">KM2</span></span><span> | ... | </span><span><span class="hljs-selector-tag">KM8</span></span><span> | </span><span><span class="hljs-selector-tag">Bulk</span></span><span> </span><span><span class="hljs-selector-tag">Data</span></span><span> |
</span></span></code></div></div></pre>
<h3 data-start="792" data-end="806">Components</h3>
<h4 data-start="808" data-end="853"><strong data-start="813" data-end="853">1. LUKS phdr (LUKS Partition Header)</strong></h4>
<p data-start="854" data-end="881">Stores metadata, including:</p>
<ul data-start="883" data-end="1004">
<li data-start="883" data-end="903">
<p data-start="885" data-end="903">Partition <strong data-start="895" data-end="903">UUID</strong></p>
</li>
<li data-start="904" data-end="923">
<p data-start="906" data-end="923"><strong data-start="906" data-end="916">Cipher</strong> in use</p>
</li>
<li data-start="924" data-end="961">
<p data-start="926" data-end="961"><strong data-start="926" data-end="941">Cipher mode</strong> (e.g., XTS-Plain64)</p>
</li>
<li data-start="962" data-end="978">
<p data-start="964" data-end="978"><strong data-start="964" data-end="978">Key length</strong></p>
</li>
<li data-start="979" data-end="1004">
<p data-start="981" data-end="1004"><strong data-start="981" data-end="1004">Master key checksum</strong></p>
</li>
</ul>
<hr data-start="1006" data-end="1009">
<h4 data-start="1011" data-end="1056"><strong data-start="1016" data-end="1056">2. Key Material Sections (KM1 – KM8)</strong></h4>
<p data-start="1058" data-end="1114">Each key material section corresponds to a <strong data-start="1101" data-end="1113">key slot</strong>.</p>
<p data-start="1116" data-end="1198">An active key slot contains the <strong data-start="1148" data-end="1162">master key</strong>, encrypted using a user’s password.</p>
<p data-start="1200" data-end="1208">Example:</p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Key Slot | Contents
-- | --
KM1 | Master key encrypted with User1 password
KM2 | Master key encrypted with User2 password
... | ...

</div></div><!--EndFragment-->
</body>
</html>