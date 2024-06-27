As a cybersecurity professional, I’ve come across various attacks that threaten network security. LLMNR poisoning is one such threat, which poses great danger if left unaddressed. In this blog, I will outline exactly what LLMNR poisoning is and its dangers as well as ways it can be avoided and combatted.

# **What is LLMNR poisoning?**

LLMNR stands for Link-Local Multicast Name Resolution and is used by Windows to resolve the names of neighbouring computers without using a domain name system (DNS) server. LLMNR works by sending out multicast queries over local networks asking if any specific computers with certain names exist and whether any have responded with their IP addresses when queried by LLMNR.

LLMNR poisoning is a man-in-the-middle (MITM) attack that exploits this protocol. An attacker sends out a fake LLMNR response pretending to be from the computer with which the name was requested; if accepted by its recipient it can then be directed towards a malicious website or login page where sensitive data could be stolen by its author.

## **How LLMNR poisoning works**

LLMNR poisoning involves intercepting LLMNR queries on a local network and responding with fake answers, forcing computers that ask for LLMNR information instead to communicate directly with the attacker instead of their intended targets. Once connected with them, attackers can capture sensitive data or carry out further attacks.

An attacker looking to collect login credentials for a website might set up a fake website and wait for users to enter their credentials on it – before using these credentials to gain entry and steal information or conduct other attacks against it.

## **Why LLMNR poisoning is a threat to network security**

LLMNR poisoning poses a serious threat to network security as it’s relatively straightforward and easy to implement, making it possible to steal information or launch further attacks. Furthermore, LLMNR queries are automatically sent out, and many computers on the network could respond by sending back replies that contain it.

LLMNR poisoning can be particularly devastating in infrastructure environments, enabling attackers to gain entry to key systems and obtain sensitive information.

### **Mitigation strategies for LLMNR poisoning**

There are several mitigation strategies that can be used to prevent LLMNR poisoning attacks:

> * **Disable LLMNR in Windows environments:** Turn off multicast name resolution to disable LLMNR via group policy. It can be found under Computer Configuration > Administrative Templates > Network > DNS Client. Set “Turn off multicast name resolution” to “Enabled” to turn off LLMNR broadcasts from the Group Policy Editor.

> * **Use DNS instead of LLMNR:** An effective way to reduce LLMNR poisoning attacks is using DNS instead of LLMNR. DNS is more secure and less susceptible to MITM attacks; by switching, all name resolution requests can be routed through secure DNS servers reducing risk from LLMNR poisoning attacks.

> * **Use network segmentation:** Network segmentation can also help prevent LLMNR poisoning attacks by isolating critical systems and limiting the impact of any LLMNR poisoning attacks. If an attacker manages to carry out an LLMNR poisoning attack in one segment, this won’t have any lasting negative impact on other segments on your network.

## **How to prevent LLMNR poisoning attacks**

In addition to mitigation strategies, there are several steps you can take to prevent LLMNR poisoning attacks:

> * **Use HTTPS instead of HTTP:** Switching to HTTPS instead of HTTP can help protect against LLMNR poisoning attacks by encrypting all information exchanged between client and server – making it more difficult for attackers to capture sensitive data and intercept communication channels.

> * **Use strong passwords:** Strong passwords can help defend against LLMNR poisoning attacks by making it more challenging for attackers to guess or crack passwords. Strong passwords should contain at least 12 characters of letters, numbers and symbols for optimal effectiveness.

> * **Keep software up to date:** Maintaining all software can also help protect against LLMNR poisoning attacks by patching any known vulnerabilities in it. Attackers frequently exploit such flaws in outdated software to carry out attacks against victims.

### **Tools for detecting and preventing LLMNR poisoning attacks**

There are several tools available for detecting and preventing LLMNR poisoning attacks:

> * **Responder:** Responder is an exceptional tool that can both perpetrate LLMNR poisoning attacks as well as detect and prevent them. Responder works by intercepting LLMNR queries and offering responses with fake replies; but it can be configured to detect and stop LLMNR poisoning attacks altogether.

> * **[Wireshark](https://www.wireshark.org/):** Wireshark is a network protocol analyzer designed to capture and examine network traffic. Additionally, it can detect LLMNR poisoning attacks by analyzing LLMNR queries and responses.

> * **[Pretender](https://github.com/RedTeamPentesting/pretender):** Pretender is a tool developed by RedTeam Pentesting to obtain machine-in-the-middle positions via spoofed local name resolution and DHCPv6 DNS takeover attacks. It primarily targets Windows hosts, as it is intended to be used for relaying attacks but can be deployed on Linux, Windows and all other platforms Go supports. Name resolution queries can be answered with arbitrary IPs for situations where the relaying tool runs on a different host than pretender. It is designed to work with tools such as [Impacket’s](https://github.com/SecureAuthCorp/impacket) ntlmrelayx.py and [krbrelayx](https://github.com/dirkjanm/krbrelayx) that handle the incoming connections for relaying attacks or hash dumping.

> * **Inveigh:** [Inveigh](https://github.com/Kevin-Robertson/Inveigh) is a cross-platform .NET IPv4/IPv6 machine-in-the-middle tool for penetration testers. This repo contains the primary C# version as well as the legacy PowerShell version.

## **Protecting your network from LLMNR poisoning**

LLMNR poisoning poses a serious threat to network security, making it important to take steps to defend it. By employing mitigation strategies and following best practices, you can prevent such attacks on your network and ensure its continued protection.

If you need assistance securing your network, don’t hesitate to reach out. Our cybersecurity specialists can work with you to develop an efficient security strategy and protect it against LLMNR poisoning or other cyber attacks.

**LLMNR Poisoning Demo**

A practical example demonstrating this attack, using Kali Linux and Responder to capture a user’s credentials from the network during an internal pen test engagement.

1) To capture the LLMNR traffic from our network, we will use Responder. Responder is an LLMNR, NBT-NS and MDNS poisoner. Start [Responder](https://github.com/SpiderLabs/Responder) by running the command:

`responder -i eth0`

![image](https://github.com/Redfox-Secuirty/What-is-LLMNR-Poisoning-and-How-to-Avoid-It/assets/173128884/34f895b8-b03c-4237-9d16-5f4c123d0f92)

2) After a while, we can observe the NTLMv2 hash of the user AL.PACINO has been captured through LLMNR poisoning.

![image](https://github.com/Redfox-Secuirty/What-is-LLMNR-Poisoning-and-How-to-Avoid-It/assets/173128884/07229c8b-55dc-4ce2-8ff3-ba9eca76109f)

This might have been triggered because the user may have tried to access an SMB share (here, “share.local”) that is unavailable in the network.

3) This captured NTLMv2 hash can be cracked using [John](https://github.com/openwall/john) or [hashcat](https://github.com/hashcat/hashcat) to obtain the cleartext password or relayed forward. A relay receives a valid authentication and forward it to other hosts, and tries to authenticate with them using the credential obtained.

To relay the authentication to hosts, we can use the ntlmrelayx python script, which is part of the impacket toolkit and relay it to all the hosts in the network, which is saved to a text file “host.txt”.

`impacket-ntlmrelayx -tf host.txt -smb2support`

4) We can observe a successful authentication with the captured credentials of the user AL.PACINO relayed to the host 10.0.2.5, thereby dumping the SAM hashes of the host.

![image](https://github.com/Redfox-Secuirty/What-is-LLMNR-Poisoning-and-How-to-Avoid-It/assets/173128884/7c9878d8-532e-4b48-8a11-a672882b1914)

Check out our walkthrough video [here](https://youtu.be/0PRtn6sqXc4).

### **TL;DR**

LLMNR poisoning can be an existential threat to network security that’s difficult to detect and avoid. By disabling LLMNR and switching over to DNS instead, as well as segmenting your network, the risk of LLMNR poisoning attacks is reduced significantly. HTTPS, strong passwords and keeping software up-to-date further protect networks against LLMNR poisoning attacks while Responder, Wireshark, Pretender and Inveigh tools allow users to detect and prevent LLMNR poisoning attacks before they cause major disruption or harm to networks.

Preventing LLMNR poisoning should be of top priority for any organization committed to network security. By adhering to the best practices outlined here, you can ensure your network remains protected and free from attacks by LLMNR poisoners.

Secure your business from cyber threats with our [pen testing services](https://redfoxsec.com/services/). Get in [touch with us now](https://redfoxsec.com/contact-us/) to discover more!