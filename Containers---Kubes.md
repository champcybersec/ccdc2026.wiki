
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
