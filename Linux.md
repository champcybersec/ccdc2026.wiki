**SniffNet** (https://github.com/GyulyVGC/sniffnet) 

Similar to GlassWire (but non-paywalled)


Linpeas https://github.com/peass-ng/PEASS-ng/blob/master/linPEAS/README.md

* **Kubernetes**

   * Kubectl(Cmd line config tool for kubernetes)
      
      * [Kubectl Command Cheatsheet](https://www.bluematador.com/learn/kubectl-cheatsheet)

      * [kubectl Quick Reference | Kubernetes](https://kubernetes.io/docs/reference/kubectl/quick-reference/)

      * [Command line tool (kubectl) | Kubernetes](https://kubernetes.io/docs/reference/kubectl/)

      * [Kubectl Reference Docs](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands)

      * [Kubernetes - Kubectl Commands](https://www.tutorialspoint.com/kubernetes/kubernetes_kubectl_commands.htm)

      * [Kubernetes - Kubectl Commands - GeeksforGeeks](https://www.geeksforgeeks.org/kubernetes-kubectl-commands/)

   * Vulnerabilities
      * [2022 Kubernetes Vulnerabilities – Main Takeaways](https://www.armosec.io/blog/kubernetes-vulnerabilities-2022/)
         * Scroll about a quarter way down to get to the actual vulnerabilities

         * Includes preventions for each vulnerability listed

         * Links found:

            * [CVE - Kubernetes](https://cve.mitre.org/cgi-bin/cvekey.cgi?keyword=kubernetes)

            * [Official CVE Feed | Kubernetes](https://kubernetes.io/docs/reference/issues-security/official-cve-feed/)

            * [kubernetes-security-announce - Google Groups](https://groups.google.com/g/kubernetes-security-announce)

            * [Kubernetes Kubernetes : Security vulnerabilities, CVEs](https://www.cvedetails.com/vulnerability-list/vendor_id-15867/product_id-34016/Kubernetes-Kubernetes.html)

            * [GitHub Advisory Database](https://github.com/advisories?query=kubernetes)

         * [The Most Common Kubernetes Security Issues and Challenges | Wiz](https://www.wiz.io/academy/common-kubernetes-security-issues)

            * Lists top 7 vulnerabilities

            * Lists at the bottom ways to avoid adding vulnerabilities

      * Security

         * [Kubernetes Security - OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Kubernetes_Security_Cheat_Sheet.html)

            * “This cheat sheet provides a starting point for securing a Kubernetes cluster.”

         * [Kubernetes Hardening Guide](https://media.defense.gov/2022/Aug/29/2003066362/-1/-1/0/CTR_KUBERNETES_HARDENING_GUIDANCE_1.2_20220829.PDF)

            * .gov pdf from NSA

               * Technical report

            * [A Closer Look at NSA/CISA Kubernetes Hardening Guidance](https://kubernetes.io/blog/2021/10/05/nsa-cisa-kubernetes-hardening-guidance/)

               * This report is talking about the older report published in 2021, not the report that is linked

            * [An Overview of the NSA Kubernetes Hardening Guide](https://www.fairwinds.com/blog/nsa-kubernetes-hardening-guide)

               * Published 2021 but updated in 2023 for new version

         * [Harden your cluster's security | Google Kubernetes Engine (GKE)](https://cloud.google.com/kubernetes-engine/docs/how-to/hardening-your-cluster)

            * Talks about Google’s kubernetes engine specifically but might be able to bring ideas over

         * [Hardening Guide - Authentication Mechanisms | Kubernetes](https://kubernetes.io/docs/concepts/security/hardening-guide/authentication-mechanisms/)

---------------------------------------------------------------------------------------------------------------------------

* **Containerd**

   * ctr

      * [Containerd Commands and Info - Platform9 Docs](https://platform9.com/docs/kubernetes/containerd-commands-and-info)

      * [ctr | containerd System Administration | Man Pages | ManKier](https://www.mankier.com/8/ctr)

      * [containerd/docs/cli.md at master](https://github.com/projectatomic/containerd/blob/master/docs/cli.md)

      * [Containerd (ctr) Privilege Escalation - HackTricks](https://book.hacktricks.xyz/linux-hardening/privilege-escalation/containerd-ctr-privilege-escalation)

         * What to expect from red team?
      * [Containers Cheatsheet](https://www.hackingnote.com/en/cheatsheets/containers/)

   * Vulnerabilities

      * [4 Categories of Container Security Vulnerabilities (& Best Practices to Reduce Risk)](https://www.veracode.com/blog/secure-development/4-categories-container-security-vulnerabilities-best-practices-reduce-risk)

      * [Container Vulnerability Scanning for Security | Sysdig](https://sysdig.com/learn-cloud-native/container-security/docker-vulnerability-scanning/)

      * [Linuxfoundation Containerd : Security vulnerabilities, CVEs](https://www.cvedetails.com/vulnerability-list/vendor_id-11448/product_id-81142/Linuxfoundation-Containerd.html)

      * https://security.snyk.io/package/linux/sles:15.0/containerd
sles

      * https://security.snyk.io/package/linux/alpine:3.12/containerd
alpine

      * [Security Bulletin: Multiple vulnerabilities in containerd may affect IBM Decision Optimization...](https://www.ibm.com/support/pages/security-bulletin-multiple-vulnerabilities-containerd-may-affect-ibm-
decision-optimization-ibm-cloud-pak-data-cve-2022-31030-cve-2022-23471)

         * Gives short description of vulnerability along with CVEID
---------------------------------------------------------------------------------------------------------------------------

* **Docker**

   * CLI

      * [Use the Docker command line](https://docs.docker.com/engine/reference/commandline/cli/)

         * List of commands and how to use them

      * [Use the Docker command line](https://docs.docker.com/engine/reference/commandline/cli/)

         * List of subcommands etc and how to use them

      * [CLI Cheat Sheet](https://docs.docker.com/get-started/docker_cheatsheet.pdf)

         * Single page pdf of simple commands for CLI

      * [Docker Commands Cheat Sheet](https://buddy.works/tutorials/docker-commands-cheat-sheet)

   * Vulnerabilities

      * [Top 5 Docker Security Vulnerabilities in 2023 - Snyk](https://snyk.io/learn/docker-security/top-5-vulnerabilities/)

         * Includes CVEID with short description and links to more descriptive sites

      * [Docker Docker : Security vulnerabilities, CVEs](https://www.cvedetails.com/vulnerability-list/vendor_id-13534/product_id-28125/Docker-Docker.html)

         * Docker security vulnerability CVE

      * https://cve.mitre.org/cgi-bin/cvekey.cgi?keyword=docker

         * Another CVE in a different format

      * https://www.opencve.io/cve?vendor=docker&product=docker

         * CVE with CVSS v2 and v3

   * Security

      * https://docs.docker.com/security/

         * How to implement different security features

      * [Docker security - Docker docs](https://docs.docker.com/engine/security/)

      * [Docker Security Cheat Sheet - OWASP]

      * (https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)

      * [Hardening Docker containers, images, and host - security toolkit - RedHat]

      * (https://www.redhat.com/en/blog/hardening-docker-containers-images-and-host-security-toolkit)

         * Hardening methods
-------------------------------------------------------------------------------------------------------------------------

* **RHEL**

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