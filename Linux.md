## Tools
* **SniffNet** (https://github.com/GyulyVGC/sniffnet) - Similar to GlassWire (but non-paywalled)
* **Linpeas** https://github.com/peass-ng/PEASS-ng/blob/master/linPEAS/README.md

## RHEL Stuff

   * Command Cheat Sheet

      * [Linux Commands – Red Hat Specific - SCADAhacker](https://scadahacker.com/library/Documents/Cheat_Sheets/Linux%20-%20RHEL%20-%20Linux%20Commands.pdf)

         * Pdf w/ list of commands w/ description

      * [RedHat Linux Commands Cheat Sheet - LinuxSimply](https://linuxsimply.com/cheat-sheets/redhat-linux-commands/)
         * List of commands w/ free pdf & docx download

   * Vulnerabilities

      * [Redhat Enterprise Linux : Security vulnerabilities, CVEs](https://www.cvedetails.com/vulnerability-list/vendor_id-25/product_id-78/Redhat-Enterprise-Linux.html)

         * CVEs

      * https://github.com/advisories?query=red+hat

      * https://access.redhat.com/security/security-updates/cve

         * RHEL official CVE

   * Security

      * [Security hardening Red Hat Enterprise Linux 9 - redhat](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html-single/security_hardening/index)

      * [Vulnerability and threat mitigation features in Red Hat Enterprise Linux - redhat](https://access.redhat.com/articles/65299)

      * [Assessing and Monitoring Security Vulnerabilities on RHEL Systems Red Hat Insights 1-latest - redhat](https://access.redhat.com/documentation/en-us/red_hat_insights/1-latest/html-single/assessing_and_monitoring_security_vulnerabilities_on_rhel_systems/index)

--------------------------------------------------------------------------------------------------

* **Ubuntu**

   * Command cheat sheet
      * [Linux Commands Cheat Sheet: Beginner to Advanced - GeeksforGeeks](https://www.geeksforgeeks.org/linux-commands-cheat-sheet/)

      * [Linux Command Cheat Sheet - Guru99](https://www.guru99.com/linux-commands-cheat-sheet.html)

      * [Linux Commands Cheat Sheet - phoenixNAP](https://phoenixnap.com/kb/linux-commands-cheat-sheet)

         * w/ free downloadable pdf

      * [Linux Commands Cheat Sheet - linux training academy](https://www.linuxtrainingacademy.com/linux-commands-cheat-sheet/)

      * [Linux Ubuntu Commands Cheat Sheet - linuxSimply](https://linuxsimply.com/cheat-sheets/ubuntu-commands/)

         * w/ free download

   * Vulnerability

      * [CVEs | Ubuntu](https://ubuntu.com/security/cves)

         * Official CVE

      * [Ubuntu : Security vulnerabilities, CVEs](https://www.cvedetails.com/vulnerability-list/vendor_id-51/Ubuntu.html)

      * https://cve.mitre.org/cgi-bin/cvekey.cgi?keyword=Ubuntu+Server+18.04

   * Security

      * [Ubuntu Server Hardening Guide - NuHarbor Security](https://www.nuharborsecurity.com/blog/ubuntu-server-hardening-guide-2)

      * [Spectre & Meltdown vulnerability/mitigation checker - Ubuntu](https://manpages.ubuntu.com/manpages/jammy/man1/spectre-meltdown-checker.1.html)

--------------------------------------------------------------------------------------------------------------------------------

* **Wazuh**

   * Command cheat sheet

      * [User manual · Wazuh documentation](https://documentation.wazuh.com/current/user-manual/index.html)

   * Vulnerability

      * [Wazuh : Security vulnerabilities, CVEs](https://www.cvedetails.com/vulnerability-list/vendor_id-19545/Wazuh.html)

      * [Open Source Vulnerability Detection | Wazuh](https://wazuh.com/use-cases/vulnerability-detection/)

   * Security

      * [Vulnerability detection - Proof of Concept guide · Wazuh documentation](https://documentation.wazuh.com/current/proof-of-concept-guide/poc-vulnerability-detection.html)


-----------------------------------------------------------------------------------------------------------------

* **Ansible**

   * Command Cheat Sheet

      * [Ansible CLI cheatsheet - ansible documentation](https://docs.ansible.com/ansible/latest/command_guide/cheatsheet.html)

      * [Ansible cheatsheet from opensource.com](https://opensource.com/sites/default/files/gated-content/osdc_cheatsheet-ansible.pdf)

         * Short 2 page pdf

   * Vulnerability

      * https://cve.mitre.org/cgi-bin/cvekey.cgi?keyword=ansible

      * https://nvd.nist.gov/vuln/search/results?form_type=Basic&results_type=overview&query=ansible&search_type=all&isCpeNameSearch=false

         * NVD for ansible

      * [Assessing Red Hat Ansible Automation Platform vulnerabilities](https://www.ansible.com/blog/assessing-red-hat-ansible-automation-platform-vulnerabilities)

      * [Redhat Ansible : CVE security vulnerabilities, versions and detailed reports](https://www.cvedetails.com/product/48886/Redhat-Ansible.html?vendor_id=25)

   * Security

      * [Using Ansible to Mitigate Network Vulnerabilities - ansible](https://www.ansible.com/blog/using-ansible-to-mitigate-network-vulnerabilities)

      * [Hack Series: Is your Ansible Package Configuration Secure? - include scurity](https://blog.includesecurity.com/2021/06/hack-series-is-your-ansible-package-configuration-secure/)

         * Describes some CVEs and gives tips on securing ansible

-----------------------------------------------------------------------------------------------------------------------

* **HAProxy**

   * Cheat Sheet

      * [HAProxy Enterprise Documentation version 2.8r1 (1.0.0-307.317) - Configuration Manual - HAProxy](https://www.haproxy.com/documentation/haproxy-configuration-manual/latest/)

      * [HAProxy​®​ Troubleshooting Reference Card](https://www.cheat-sheets.org/saved-copy/HAPROXY-Troubleshooting-Reference-Card-v1.0.pdf)

         * Pdf

   * Vulnerability

      * [Haproxy : Security vulnerabilities, CVEs](https://www.cvedetails.com/vulnerability-list/vendor_id-11969/Haproxy.html)

      * https://cve.mitre.org/cgi-bin/cvekey.cgi?keyword=HAProxy




<html><head></head><body><h1>2026 Script Inspiration</h1>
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
GitLab:
https://gitlab.com/nuccdc/tools/-/tree/master/scripts/unix/default_pamconfs/debian?ref_type=heads
<p><strong>Description:</strong> All the defaults for PAM that we should probably have.</p>
<p><strong>Notes:</strong> Take these into consideration for how we can harden Pam better.</p>
<hr>
<h2>TODO / Research Items</h2>

Item | Notes
-- | --
Falco plugins | —
Hardening WordPress | [Official Guide for Hardening](https://developer.wordpress.org/advanced-administration/security/hardening/)
Teleport harden | What on god's green earth does Teleport run on?
What CRI are they using | —
Top level links page | —

</body></html>