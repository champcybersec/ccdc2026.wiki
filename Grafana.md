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