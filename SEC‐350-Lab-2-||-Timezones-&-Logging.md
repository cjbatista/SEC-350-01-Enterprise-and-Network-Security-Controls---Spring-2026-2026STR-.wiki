<html>
<body>
<!--StartFragment--><html><head></head><body><h1>SEC350 Syslog Lab Wiki - charles.batista</h1>
<hr>
<h2>3.0 Log Organization</h2>
<p><strong>Goal:</strong> Stop dumping all remote logs into /var/log/messages or /var/log/secure on log01. Instead, organize them into a directory hierarchy using a custom rsyslog drop-in config file.</p>
<h3>Steps Done:</h3>
<p><strong>On log01 — Re-comment the UDP/TCP input lines in the main rsyslog config:</strong></p>
<p>Command: <code>sudo nano /etc/rsyslog.conf</code></p>
<ul>
<li>What it does: Opens the main rsyslog config file in the nano text editor with root permissions.</li>
<li>What I did: Scrolled down to find the UDP and TCP input lines and confirmed they were already commented out with #. The lines looked like this:</li>
</ul>
<pre><code># Provides UDP syslog reception
#module(load="imudp")
#input(type="imudp" port="514")

# Provides TCP syslog reception
#module(load="imtcp")
#input(type="imtcp" port="514")
</code></pre>
<ul>
<li>Why: The main config should not handle remote log reception anymore. That will be handled by the drop-in file instead.</li>
<li>Saved with Ctrl+S, exited with Ctrl+X.</li>
</ul>
<hr>
<p><strong>On log01 — Download the drop-in config file:</strong></p>
<p>Command: <code>cd /etc/rsyslog.d</code></p>
<ul>
<li>What it does: Changes directory to where rsyslog drop-in config files are stored. Any .conf file in this directory is automatically included by rsyslog.</li>
</ul>
<p>Command: <code>sudo curl -o 03-sec350.conf https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf</code></p>
<ul>
<li>What it does: Downloads the file from GitHub and saves it as 03-sec350.conf in the current directory (/etc/rsyslog.d/).</li>
<li>-o flag: Tells curl to save the output to a file. The filename comes right after -o, then the URL comes last.</li>
<li>sudo: Needed because /etc/rsyslog.d/ requires root permissions to write to.</li>
</ul>
<p>Command: <code>cat 03-sec350.conf</code></p>
<ul>
<li>What it does: Prints the contents of the file to the screen so you can verify it downloaded correctly.</li>
<li>What I saw:</li>
</ul>
<pre><code>module(load="imudp")
input(type="imudp" port="514" ruleset="RemoteDevice")
template(name="DynFile" type="string"
    string="/var/log/remote-syslog/%HOSTNAME%/%$YEAR%.%$MONTH%.%$DAY%.%PROGRAMNAME%.log"
)
ruleset(name="RemoteDevice"){
    action(type="omfile" dynaFile="DynFile")
}
</code></pre>
<p><strong>What the 03-sec350.conf file does:</strong></p>
<ul>
<li>module(load="imudp") — Loads the UDP input module so rsyslog can receive logs over UDP.</li>
<li>input(type="imudp" port="514" ruleset="RemoteDevice") — Listens on UDP port 514 and sends any incoming messages to the "RemoteDevice" ruleset.</li>
<li>template(name="DynFile") — Defines a dynamic file path template. It creates log files organized by: /var/log/remote-syslog/[hostname]/[year].[month].[day].[programname].log</li>
<li>ruleset(name="RemoteDevice") — Defines what to do with incoming remote logs: write them to the dynamic file path defined by the DynFile template.</li>
</ul>
<h3>Mistakes I Made:</h3>
<ol>
<li>
<p><strong>Ran curl without the -o flag.</strong> I ran: <code>sudo curl https://raw.githubusercontent.com/...</code></p>
<ul>
<li>What happened: It printed the file contents to the screen but did NOT save it. When I tried <code>cat 03-sec350.conf</code> it said "No such file or directory."</li>
<li>Fix: Always use -o to save: <code>sudo curl -o [filename] [URL]</code></li>
</ul>
</li>
<li>
<p><strong>Put the URL in the -o spot.</strong> I ran: <code>sudo curl -o https://raw.githubusercontent.com/...</code></p>
<ul>
<li>What happened: curl said "no URL specified" because it thought the URL was the output filename and there was no URL given.</li>
<li>Fix: The order is: <code>curl -o [filename] [URL]</code>. Filename first, URL last.</li>
</ul>
</li>
<li>
<p><strong>Tried to use apt on log01.</strong> I ran: <code>sudo apt install tree</code></p>
<ul>
<li>What happened: "apt: command not found"</li>
<li>Why: log01 runs Rocky Linux (RHEL-based), not Debian/Ubuntu. Rocky uses yum, not apt.</li>
<li>Fix: <code>sudo yum install tree</code></li>
</ul>
</li>
</ol>
<hr>
<h2>3.1 Restart rsyslog and Test</h2>
<p><strong>Goal:</strong> Restart rsyslog on log01 so it picks up the new drop-in config, then test by sending a log from web01.</p>
<h3>Steps Done:</h3>
<p><strong>On log01 — Restart rsyslog:</strong></p>
<p>Command: <code>sudo systemctl restart rsyslog</code></p>
<ul>
<li>What it does: Restarts the rsyslog service so it reads the new 03-sec350.conf drop-in file.</li>
</ul>
<hr>
<p><strong>On web01 — Send a test log message:</strong></p>
<p>First I had to get to web01. From mgmt01:</p>
<p>Command: <code>ssh charles@172.16.50.3</code></p>
<ul>
<li>What it does: SSH into web01 from mgmt01 using the DMZ IP address.</li>
</ul>
<p>Command: <code>logger -t test "I am testing rsyslog from web01"</code></p>
<ul>
<li>What it does: Sends a syslog message to the local system. The -t flag sets the "tag" (program name) to "test". The message is "I am testing rsyslog from web01".</li>
<li>Why: web01's rsyslog client is configured to forward logs to log01, so this message should show up in log01's remote syslog directory.</li>
</ul>
<hr>
<p><strong>On log01 — Verify the log was received:</strong></p>
<p>Command: <code>sudo ls -lR /var/log/remote-syslog/</code></p>
<ul>
<li>What it does: Lists all files recursively inside /var/log/remote-syslog/ with detailed info (permissions, owner, size, date).</li>
<li>-l: Long format listing</li>
<li>-R: Recursive (shows files in subdirectories)</li>
<li>sudo: Needed because the directory is owned by root.</li>
<li>What I saw: A directory called web01-charles with a file 2026.02.01.test.log inside it.</li>
</ul>
<p>Command: <code>sudo cat /var/log/remote-syslog/web01-charles/2026.02.01.test.log</code></p>
<ul>
<li>What it does: Prints the contents of the test log file.</li>
<li>What I saw: <code>2026-02-01T14:32:05-05:00 web01-charles test[24892]: i am testing rsyslog from web01</code></li>
<li>This confirms the log was received from web01 and saved with the correct hostname, date, and program name.</li>
</ul>
<h3>Mistakes I Made:</h3>
<ol>
<li>
<p><strong>Ran ls without sudo.</strong> I ran: <code>ls -lR /var/log/remote-syslog/</code></p>
<ul>
<li>What happened: "Permission denied"</li>
<li>Fix: <code>sudo ls -lR /var/log/remote-syslog/</code></li>
</ul>
</li>
<li>
<p><strong>Typo in filename.</strong> I ran: <code>sudo cat /var/log/remote-syslog/web01-charles/2026.02.01.text.log</code></p>
<ul>
<li>What happened: "No such file or directory"</li>
<li>Why: I typed "text" instead of "test". The filename is based on the program name from the logger -t flag.</li>
</ul>
</li>
</ol>
<hr>
<h2>4.0 Web01: Logging Authorization Events</h2>
<p><strong>Goal:</strong> Configure web01 to forward authentication (auth) events to log01 so failed and successful logins are captured remotely.</p>
<h3>Steps Done:</h3>
<p><strong>On web01 — Check what config file exists:</strong></p>
<p>Command: <code>ls /etc/rsyslog.d/</code></p>
<ul>
<li>What it does: Lists the drop-in config files for rsyslog on web01.</li>
<li>What I saw: sec350.conf</li>
</ul>
<p>Command: <code>cat /etc/rsyslog.d/sec350.conf</code></p>
<ul>
<li>What it does: Shows the current contents of the client config.</li>
<li>What I saw: <code>*.notice @172.16.50.5</code></li>
<li>This means: forward all messages at notice level or higher to log01 (172.16.50.5) over UDP (single @ = UDP).</li>
<li>Note: I had to use the full path <code>/etc/rsyslog.d/sec350.conf</code>. Just typing <code>cat sec350.conf</code> gave "No such file or directory" because I was not in that directory.</li>
</ul>
<p><strong>On web01 — Edit the rsyslog client config:</strong></p>
<p>Command: <code>sudo nano /etc/rsyslog.d/sec350.conf</code></p>
<ul>
<li>What it does: Opens the client config file to edit it.</li>
<li>What I did: Added <code>auth.* @172.16.50.5</code> above the existing line.</li>
<li>Final file:</li>
</ul>
<pre><code>auth.* @172.16.50.5
*.notice @172.16.50.5
</code></pre>
<ul>
<li>auth.* means: forward ALL auth facility messages (any level) to log01.</li>
<li>The @ symbol means send over UDP. @@ would be TCP.</li>
</ul>
<p>Command: <code>sudo systemctl restart rsyslog</code></p>
<ul>
<li>What it does: Restarts rsyslog on web01 so it picks up the new auth forwarding rule.</li>
</ul>
<p><strong>IMPORTANT:</strong> This config line goes on web01 (the client), NOT log01 (the server). Putting it on log01 would create a logging loop where log01 keeps forwarding its own logs back to itself, which will quickly fill up the hard drive.</p>
<h3>How to forward auth events on Linux:</h3>
<ul>
<li>Add <code>auth.* @[log server IP]</code> to the rsyslog client config file (in /etc/rsyslog.d/).</li>
<li>auth is the syslog facility for authentication messages (login attempts, password changes, sudo, etc.).</li>
<li>.* means all severity levels (debug, info, warning, error, critical, etc.).</li>
<li>@ means send over UDP. @@ means TCP.</li>
<li>Restart rsyslog after making changes.</li>
</ul>
<hr>
<h2>4.1 rw01 -&gt; ssh -&gt; web01 (Failed Login Test)</h2>
<p><strong>Goal:</strong> SSH into web01 from rw01 and intentionally fail a login at least once, then verify the failed login shows up in log01's remote syslog.</p>
<h3>Steps Done:</h3>
<p><strong>On mgmt01 — SSH into rw01:</strong></p>
<p>Command: <code>ssh charles@[rw01 IP]</code></p>
<ul>
<li>What it does: SSH into the road warrior VM from mgmt01.</li>
</ul>
<p><strong>On rw01 — Check networking:</strong></p>
<p>Command: <code>ip addr</code></p>
<ul>
<li>What it does: Shows all network interfaces and their IP addresses on rw01.</li>
<li>What I saw: rw01 is on 10.0.17.12/24 (WAN network).</li>
</ul>
<p>Command: <code>ip route</code></p>
<ul>
<li>What it does: Shows the routing table — where traffic gets sent.</li>
<li>What I saw: default gateway was 10.0.17.2, but fw01's WAN interface is 10.0.17.112. This was wrong.</li>
</ul>
<p><strong>On rw01 — Fix default gateway:</strong></p>
<p>Command: <code>sudo ip route del default</code></p>
<ul>
<li>What it does: Removes the current default route (gateway).</li>
</ul>
<p>Command: <code>sudo ip route add default via 10.0.17.112</code></p>
<ul>
<li>What it does: Sets fw01 (10.0.17.112) as the new default gateway so rw01 can route traffic through the firewall to reach web01 in the DMZ.</li>
</ul>
<p><strong>On rw01 — SSH into web01 and fail a login:</strong></p>
<p>Command: <code>ssh invaliduser@172.16.50.3</code></p>
<ul>
<li>What it does: Tries to SSH into web01 with an invalid username, which generates a failed authentication event.</li>
<li>Why: We need a failed login to show up in the auth logs on log01.</li>
</ul>
<hr>
<p><strong>On log01 — Verify the failed login was logged:</strong></p>
<p>Command: <code>sudo ls -lR /var/log/remote-syslog/web01-charles/</code></p>
<ul>
<li>What it does: Lists all log files received from web01.</li>
</ul>
<p>Command: <code>sudo cat /var/log/remote-syslog/web01-charles/2026.02.01.sshd.log</code></p>
<ul>
<li>What it does: Shows the SSH authentication logs forwarded from web01.</li>
<li>What I saw: Multiple "authentication failure" and "user unknown" entries from the failed login attempts.</li>
</ul>
<h3>Mistakes I Made:</h3>
<ol>
<li>
<p><strong>Tried to SSH into web01 directly from rw01 without fixing the gateway.</strong> I ran: <code>ssh charles@172.16.50.3</code></p>
<ul>
<li>What happened: "No route to host"</li>
<li>Why: rw01's default gateway was wrong (10.0.17.2 instead of 10.0.17.112 where fw01 is). Traffic couldn't get to the DMZ.</li>
<li>Fix: Changed the default gateway to fw01's WAN IP (10.0.17.112).</li>
</ul>
</li>
<li>
<p><strong>Checked /var/log/remote-syslog/ on web01 instead of log01.</strong></p>
<ul>
<li>What happened: "No such file or directory"</li>
<li>Why: The remote syslog directory is on the LOG SERVER (log01), not on the client (web01). web01 forwards its logs TO log01.</li>
</ul>
</li>
</ol>
<hr>
<h2>5.0 fw01: Logging Authorization Events (VyOS)</h2>
<p><strong>Goal:</strong> Configure VyOS firewall (fw01) to send authentication messages to log01, then test by logging in and out with a failed attempt.</p>
<h3>Steps Done:</h3>
<p><strong>On fw01 — Configure syslog forwarding:</strong></p>
<p>Command: <code>configure</code></p>
<ul>
<li>What it does: Enters VyOS configuration mode. You must be in configure mode to make any changes.</li>
</ul>
<p>Command: <code>set system syslog remote 172.16.50.5 facility authpriv level info</code></p>
<ul>
<li>What it does: Configures VyOS to forward authpriv facility messages at info level and above to log01 (172.16.50.5).</li>
<li>remote: specifies this is for a remote syslog server.</li>
<li>facility authpriv: covers both auth and private auth messages (login, sudo, etc.).</li>
<li>level info: forwards info, warning, error, critical, alert, and emergency level messages.</li>
</ul>
<p>Command: <code>commit</code></p>
<ul>
<li>What it does: Applies the configuration changes in VyOS. Nothing takes effect until you commit.</li>
</ul>
<p>Command: <code>save</code></p>
<ul>
<li>What it does: Saves the configuration to disk so it persists across reboots. Without this, changes are lost on restart.</li>
</ul>
<p>Command: <code>show system syslog</code></p>
<ul>
<li>What it does: Displays the current syslog configuration on VyOS. Used to verify the remote forwarding was set up correctly.</li>
<li>What I saw:</li>
</ul>
<pre><code>remote 172.16.50.5 {
    facility authpriv {
        level info
    }
}
</code></pre>
<p><strong>On fw01 — Exit and log back in with a failed attempt:</strong></p>
<p>Command: <code>exit</code></p>
<ul>
<li>What it does: Exits VyOS. Repeated exits bring you back to the login prompt or disconnects SSH.</li>
<li>What I did: Exited multiple times, then logged back in. Intentionally typed the wrong password at least once to generate a failed auth event.</li>
</ul>
<hr>
<p><strong>On log01 — Verify fw01 auth logs arrived:</strong></p>
<p>Command: <code>sudo yum install tree</code></p>
<ul>
<li>What it does: Installs the "tree" command on Rocky Linux. Tree displays directory structures in a visual tree format.</li>
</ul>
<p>Command: <code>sudo tree /var/log/remote-syslog/</code></p>
<ul>
<li>What it does: Shows the entire remote syslog directory structure in a visual tree format.</li>
<li>What I saw:</li>
</ul>
<pre><code>/var/log/remote-syslog/
├── fw01-charles
│   ├── 2026.02.01.login.log
│   └── 2026.02.01.(systemd).log
└── web01-charles
    ├── 2026.02.01.rsyslogd.log
    ├── 2026.02.01.run-parts.log
    ├── 2026.02.01.sshd.log
    ├── 2026.02.01.sudo.log
    ├── 2026.02.01.systemd-logind.log
    └── 2026.02.01.test.log
</code></pre>
<p>Command: <code>sudo cat /var/log/remote-syslog/fw01-charles/2026.02.01.login.log</code></p>
<ul>
<li>What it does: Shows the login auth logs forwarded from fw01.</li>
<li>What I saw: Failed and successful login attempts from fw01.</li>
</ul>
<h3>Mistakes I Made:</h3>
<ol>
<li>
<p><strong>Used wrong VyOS syslog syntax.</strong> I ran: <code>set system syslog host 172.16.50.5 facility auth level all</code></p>
<ul>
<li>What happened: "Configuration path: system syslog [host] is not valid. Set failed."</li>
<li>Why: VyOS uses <code>remote</code> not <code>host</code> for remote syslog servers.</li>
<li>Fix: <code>set system syslog remote 172.16.50.5 facility authpriv level info</code></li>
</ul>
</li>
<li>
<p><strong>Typed the wrong IP for log01.</strong> I initially typed 172.16.50.0 instead of 172.16.50.5.</p>
<ul>
<li>Fix: Always double check IPs against the IP assignment table.</li>
</ul>
</li>
<li>
<p><strong>Could not SSH into fw01 from mgmt01.</strong> Tried: <code>ssh charles@172.16.150.2</code> and <code>ssh vyos@172.16.150.2</code></p>
<ul>
<li>What happened: "Connection refused" on all IPs (WAN, DMZ, LAN).</li>
<li>Why: SSH was not accessible on fw01 from those interfaces. Needed to access via console.</li>
<li>Fix: Opened fw01 directly via its QEMU/Proxmox console.</li>
</ul>
</li>
<li>
<p><strong>Forgot fw01 credentials after exiting.</strong></p>
<ul>
<li>Fix: Check Tech Journal for credentials. Default VyOS credentials are often vyos/vyos.</li>
</ul>
</li>
</ol>
<hr>
<h2>How to Change a VyOS Password</h2>
<p>On fw01 in configure mode:</p>
<pre><code>configure
set system login user [username] authentication plaintext-password [newpassword]
commit
save
</code></pre>
<hr>
<h2>How to Forward Auth Events from VyOS to Remote Syslog</h2>
<pre><code>configure
set system syslog remote [log server IP] facility authpriv level info
commit
save
</code></pre>
<ul>
<li>Use <code>authpriv</code> for authentication messages on VyOS.</li>
<li><code>remote</code> is the correct keyword (not <code>host</code>).</li>
<li>Must commit and save after making changes.</li>
</ul>
<hr>
<h2>How to Forward Auth Events on Linux (rsyslog client)</h2>
<p>Add this line to /etc/rsyslog.d/[config file].conf:</p>
<pre><code>auth.* @[log server IP]
</code></pre>
<ul>
<li>auth.* = all auth messages at any level</li>
<li>@ = UDP, @@ = TCP</li>
<li>Restart rsyslog: sudo systemctl restart rsyslog</li>
</ul>
<hr>
<h2>Key Commands Reference</h2>

Command | What it does
-- | --
ssh charles@[IP] | SSH into a machine
sudo nano [file] | Edit a file as root
cat [file] | Print file contents
ls -lR [dir] | List files recursively with details
sudo tree [dir] | Show directory structure visually
sudo systemctl restart rsyslog | Restart the rsyslog service
sudo systemctl status rsyslog | Check if rsyslog is running
logger -t [tag] "[message]" | Send a syslog message
sudo curl -o [filename] [URL] | Download a file from URL
sudo yum install [package] | Install a package on Rocky Linux
sudo apt install [package] | Install a package on Ubuntu/Debian
ip addr | Show network interfaces and IPs
ip route | Show routing table
sudo ip route del default | Remove default gateway
sudo ip route add default via [IP] | Set a new default gateway
configure (VyOS) | Enter VyOS config mode
commit (VyOS) | Apply VyOS config changes
save (VyOS) | Save VyOS config to disk
show system syslog (VyOS) | Show VyOS syslog config
exit | Exit current session/mode


<hr>
<h2>Reflections / Observations</h2>
<ul>
<li>The -o flag in curl is easy to mess up. Remember: curl -o [filename] [URL]. The filename goes right after -o, URL is always last.</li>
<li>Rocky Linux uses yum, not apt. Always check what distro you're on before trying to install packages.</li>
<li>Always use sudo when working with /var/log/remote-syslog/ — it is owned by root.</li>
<li>The rsyslog client config (auth forwarding) goes on the SOURCE machine (web01), not the log server (log01). Putting it on the wrong machine creates a logging loop.</li>
<li>VyOS uses <code>remote</code> not <code>host</code> for remote syslog configuration. The syntax is different from Linux rsyslog.</li>
<li>VyOS requires commit AND save. Commit applies changes, save persists them across reboots.</li>
<li>rw01 needed its default gateway fixed to reach web01 through the firewall. Always check ip route if you get "No route to host."</li>
<li>fw01 may need to be accessed via console (Proxmox/QEMU) rather than SSH depending on the lab setup.</li>
<li>Log files are named dynamically based on hostname, date, and program name. Always check the actual filenames with ls before trying to cat them.</li>
<li>Always use the full path when using cat on files in other directories. <code>cat sec350.conf</code> will fail if you are not in that directory. Use <code>cat /etc/rsyslog.d/sec350.conf</code> instead.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>