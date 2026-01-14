<html><head></head><body><h1>Resources &amp; Script Inspiration</h1>
<h2>LinPEAS</h2>
<p><strong>GitHub:</strong> https://github.com/peass-ng/PEASS-ng/tree/master/linPEAS</p>
<p><strong>Description:</strong> A script that searches for possible paths to escalate privileges on Linux/Unix*/MacOS hosts.</p>
<p><strong>Notes:</strong> Decent prebuilt script that can do a lot for us if we need fast privilege escalation.</p>
<hr>
<h2>Grafana</h2>
<p><strong>Documentation:</strong> https://grafana.com/docs/grafana/latest/setup-grafana/configure-security/</p>
<p><strong>Description:</strong> Grafana documentation on security.</p>
<p><strong>Notes:</strong></p>
<ul>
<li>If internal service only, block any connection to other subnets and public network in firewall</li>
<li>Standard box hardening and audit</li>
<li>Check service accounts and API keys for any unknowns</li>
<li>Configure secret scanning or immediately regenerate keys (research needed)</li>
<li>Disable anonymous access</li>
<li>Check viewer query permissions</li>
<li>Check request security settings (restricts access to things Grafana should be able to access but users shouldn't)</li>
<li>Enable secure cookies</li>
<li>Enforce domain verification</li>
</ul>
<hr>
<h2>kube-bench</h2>
<p><strong>GitHub:</strong> https://github.com/aquasecurity/kube-bench</p>
<p><strong>Description:</strong> Kubernetes health check script.</p>
<p><strong>Notes:</strong> I need this personally - NU used a YAML file to deploy this - use a separate dir for bins (can be compressed).</p>
<hr>
<h2>Default PAM Conf</h2>
<p><strong>GitLab:</strong> https://gitlab.com/nuccdc/tools/-/tree/master/scripts/unix/default_pamconfs/debian?ref_type=heads</p>
<p><strong>Description:</strong> All the defaults for PAM that we should probably have.</p>
<p><strong>Notes:</strong> Steal these.</p>
<hr>
<h2>TODO / Research Items</h2>

Item | Notes
-- | --
Falco plugins | —
Debian packages for hardening / one-liner from GitHub (clam) | —
Hardening WordPress | Wordpress template box on Debian
Teleport harden | What on god's green earth does Teleport run on?
What CRI are they using | —
Top level links page | —

</body></html>