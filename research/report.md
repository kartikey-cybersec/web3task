# BlueMoon Chrome-to-Windows Exploit Chain: Research Report  
First of all, Thanks for giving me this opportunity.
The assessment demands a report but I will try to make something out of my own understanding and I'll try to keeep the report more specific to what I understand without giving you an whole AI generated report.
## 1. Summary
BlueMoon is an exploit kit which is recently identified by Proofpoint. It's information involves a chain based on exploiting two vulnerabilities in Chrome/V8 and one in Windows kernel related to local privilege escalation or you can say ALPC. So it starts with the exploitation of malicious web content, a V8 type-confusion vulnerability, crossing the sandbox boundary in V8 with a second V8 vulnerability, and finally gaining extra privileges through a Windows kernel vulnerability ALPC/WNF. I remember a tryhackme lab called "Blue" that i solved which was also quite similar to this windows vulnerability. According to Proofpoint, after the process a launcher code was injected into Chrome parent process and a specified command is run. In the observed cases, the default command was downloading and executing another file.

I have never heard of bluemoon before this assessment, so this what I understand about this attack after reading the proofpoint's blog about Bluemoon here https://www.proofpoint.com/us/blog/threat-insight/once-bluemoon-multiple-state-aligned-threat-actors-rapidly-adopt-novel-exploit 
It was also mentioned in the assessment.

## 2. The three vulnerabilities

1. CVE-2026-85046 -V8 type confusion 
2. CVE-2026-87491 - V8 out of bounds write
3. CVE-2026-85880 - Windows ALPC local privilege escalation

### 2.1 CVE-2026-85046 - V8 type confusion

V8 refers to the JavaScript engine of Google Chrome that executes JavaScript code in web pages.
In type confusion, the program misinterprets the data type of a value, which may lead to improper memory access.
As mentioned by Proofpoint, this vulnerability was exploited by BlueMoon through the manipulation of an array being sorted (Array.prototype.sort) by Chrome. This led to an exploitation of the behavior of V8's JIT compiler with regards to the array, thus allowing the hacker to have some memory access controls.

### 2.2 CVE-2026-87491 - V8 out of bounds write / sandbox escape stage

Out of bounds writes occur when an application attempts to write data beyond its designated memory region.
During the BlueMoon exploit, Proofpoint observed that attackers leveraged this bug by updating WebAssembly module metadata details and overwriting the function bodies of compiled code. This enabled them to run their native code outside the sandboxed environment.
It should be noted that running the native code outside the V8 sandbox does not necessarily give the attackers total control of the Windows environment.

### 2.3 CVE-2026-85880 - Windows ALPC local privilege escalation

The ALPC stands for Advanced Local Procedure Call. It is one of the functions of Windows OS used for communication between various processes.
This vunerability is a buffer overflow in Windows ALPC that can be exploited by a local attacker to obtain elevated privileges in the system.
Proofpoint has reported that during this stage BlueMoon exploited ALPC functionality along with the functionality of the Windows Notification Facility (WNF). The aim was to gain additional permissions for the compromised browser process.

## 3. Attack chain and security boundaries

1. First step: The victim accesses the malicious website via a link from the phishing email.
2. Chrome browser exploit: The cyber criminal uses V8 type confusion vulnerability to exploit a flaw in the V8 JavaScript Engine.
3. Escape from sandbox: Windows out of bonds vulnerability allows for escaping from the V8 sandbox and executing the native code within the Chrome browser renderer.
4. Windows privileges escalation: Windows alpc vulnerability is used to exploit the ALPC component of Windows and escalate privileges.
5. Execution step: The cyber criminal tries to exploit the parent Chrome browser process and runs a certain command.
6. Delivery of payload: The Proofpoint research team has seen the use of curl in order to download an executable and run it in the Windows temp directory.

### Important boundaries

However, in the course of my study, I realized that Chrome and Windows use distinct security measures to secure the system
These are the key security boundaries in regards to BlueMoon
Renderer Process: The renderer is tasked with the duty of rendering webpages and processing their content. Chrome limits its permissions since webpages have the potential of containing malicious code.
V8 Sandbox: This is an extra measure of security around the JavaScript engine. It limits memory operations. The second BlueMoon vulnerability was aimed at this security boundary
Chrome Browser Process (Broker): This process handles vital browser activities and has greater permissions compared to the renderer. According to Proofpoint, BlueMoon then focused on targeting this process
Windows Kernel: This security boundary controls essential operating system functions such as memory and processes permissions. The ALPC vulnerability attacked the Windows kernel
Site Isolation: This Chrome security feature ensures that each website is kept isolated into separate processes. However, site isolation reduces the risk associated with a hacked webpage but cannot resolve Chrome or Windows vulnerabilities

## 6. Mitigation Steps

From the research, the following can be done to mitigate against such an attack in the future:
-Ensure that Chrome and any other Chromium browsers are always up-to-date
-Ensure that there is installation of the appropriate Windows security updates
-Make sure that the Chrome Sandbox and Site Isolation remains active
-Use endpoint protection to track any suspicious browser activities
-Check for any strange child processes from Chrome
-Limit unnecessary administrative rights
-Check browser extensions
-Applying vendor security patches is the most important step because these updates fix the actual     vulnerabilities

## 7. Evidence and confidence level
Findings - Evidence Source - Confidence
1. cve-2026-85046 affects V8 - Google and CVE records - High
2. cve-2026-87491 affects V8 - Google and CVE records - High
3. cve-2026-85880 affects Windows ALPC - Microsoft and NVD - High
4. All three were used together - proofpoint research - High
5. This Chain can affect every chrome or windows system - Not supported by research - Low

## 8. Conclusion
BlueMoon Exploit Chain demonstrates how an attacker can leverage different vulnerabilities together to get increased access to the system.

The chain begins with a vulnerability in Chrome, then it involves a V8 sandbox escape and finally a Windows privilege escalation vulnerability.

Learning about this chain allowed me to realize the significance of browser security and permissions on Windows, and that sandboxing and patching were important. In addition, the relevance of monitoring the browser process and any unusual activity became clear.

## References

1. Proofpoint, Once in a BlueMoon: Multiple State-Aligned Threat Actors Rapidly Adopt Novel Exploit Chain Using Chrome and Windows Zero-Days, 9 September 2026: https://www.proofpoint.com/us/blog/threat-insight/once-bluemoon-multiple-state-aligned-threat-actors-rapidly-adopt-novel-exploit
2. Google Chrome Releases, Stable Channel Update for Desktop, 3 September 2026: https://chromereleases.googleblog.com/2026/09/stable-channel-update-for-desktop_01882797386.html
3. Google Chrome Releases, Stable Channel Update for Desktop, 8 September 2026: https://chromereleases.googleblog.com/2026/09/stable-channel-update-for-desktop_0808145027.html
5. Microsoft Security Response Center, CVE-2026-85880: https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-85880
6. NIST National Vulnerability Database, CVE-2026-85880: https://nvd.nist.gov/vuln/detail/cve-2026-85880
7. BleepingComputer, New 'BlueMoon' kit exploited Windows and Chrome zero-day flaws, 10 September 2026: https://www.bleepingcomputer.com/news/security/new-bluemoon-kit-exploited-windows-and-chrome-zero-day-flaws/
8. Web3Task-supplied reference repository: https://github.com/AmpedWasTaken/BlueMoon-Windows-Exploit-Chain

