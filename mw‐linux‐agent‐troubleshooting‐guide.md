<html><head></head><body><h1>MW-Agent Debugging Cheat Sheet</h1>
<h2>Agent Status &amp; Health</h2>
<pre><code class="language-bash">systemctl status mw-agent
sudo systemctl restart mw-agent
mw-agent version
</code></pre>
<h2>Log Inspection</h2>
<pre><code class="language-bash">journalctl -u mw-agent -f
journalctl -u mw-agent -n 100 --no-pager
journalctl -u mw-agent --since "30 min ago"
</code></pre>
<h2>Network &amp; Connectivity</h2>
<pre><code class="language-bash">curl -v https://app.middleware.io:443
ss -tlnp | grep 9319
netstat -tlnp | grep 9319
nslookup app.middleware.io:443
dig app.middleware.io:443
curl -I  https://app.middleware.io:443

</code></pre>
<h2>Useful Environment Variables</h2>

Variable | Description | Example
-- | -- | --
MW_API_KEY | API key for auth | export MW_API_KEY="xxx"
MW_TARGET | Backend target URL | export MW_TARGET="https://..."
MW_AGENT_PORT | Agent listen port | export MW_AGENT_PORT="9319"


<h2>Quick Diagnostic Script</h2>
<pre><code class="language-bash">#!/bin/bash
echo "=== MW-Agent Diagnostics ==="
echo ""
echo "--- Agent Status ---"
systemctl is-active mw-agent
echo ""
echo "--- Agent Process ---"
ps aux | grep mw-agent | grep -v grep
echo ""

echo ""
echo "--- Recent Errors (last 50 lines) ---"
journalctl -u mw-agent -n 50 --no-pager | grep -i "error\|warn\|fatal"
echo ""

echo "--- Memory Usage ---"
ps -o pid,rss,vsz,comm -p $(pgrep mw-agent) 
echo ""
echo "=== Done ==="
</code></pre></body></html>