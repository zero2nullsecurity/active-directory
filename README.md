# Active Directory Pentesting — Complete Learning Roadmap

A comprehensive 84-day structured learning path for mastering Active Directory penetration testing, from Windows fundamentals to advanced exploitation techniques.

## 🎯 Learning Objectives

By completing this roadmap, you will be able to:

- Understand Windows architecture and internals
- Administer Windows Server and Active Directory environments
- Perform complete AD enumeration and attack path analysis
- Execute and detect common AD attacks and misconfigurations
- Conduct authorized AD security assessments
- Document findings and provide remediation recommendations

## 📚 Learning Phases

| Phase | Duration | Focus Area |
|-------|----------|------------|
| 01 | Days 1-7 | Windows Fundamentals |
| 02 | Days 8-14 | Windows Server Administration |
| 03 | Days 15-28 | Active Directory Fundamentals |
| 04 | Days 29-35 | Authentication and Protocols |
| 05 | Days 36-49 | Active Directory Enumeration |
| 06 | Days 50-63 | AD Attacks and Misconfigurations |
| 07 | Days 64-77 | Privilege Escalation and Red Teaming |
| 08 | Days 78-84 | Final AD Pentesting Project |

## 🖥️ Lab Environment

### Required VMs

| VM | Role | Purpose |
|----|------|---------|
| Windows Server 2019/2022 | Domain Controller | Host AD DS, DNS, DHCP |
| Windows 10/11 | Domain Client | Test client machine |
| Kali Linux | Attacker Machine | Enumeration and exploitation |

### Domain Configuration
- **Domain Name:** `corp.local`
- **Network:** Isolated virtual network (Host-only or Internal)

### Lab Progression
1. Install Windows Server
2. Install AD DS role
3. Create domain `corp.local`
4. Create users, groups, and OUs
5. Join Windows client to domain
6. Configure Group Policy
7. Test authentication
8. Perform enumeration
9. Create intentionally vulnerable configurations
10. Conduct authorized pentesting and remediation

## 📖 Resources

### Primary Resources
- [TryHackMe - Windows and AD Fundamentals](https://tryhackme.com)
- [TryHackMe - Compromising Active Directory](https://tryhackme.com)
- [HackTheBox - Introduction to Active Directory](https://academy.hackthebox.com)
- [Microsoft Learn - AD DS Documentation](https://docs.microsoft.com)

### Recommended Order
1. TryHackMe - Active Directory Basics
2. Microsoft Learn - AD DS Learning Path
3. HackTheBox - Introduction to Active Directory

## ⚠️ Important Notes

- **Ethical Use Only:** All techniques must be practiced only in your own isolated lab environment or with explicit written authorization
- **Isolation Required:** Keep your lab in an isolated virtual network, never connected to production networks
- **Documentation:** Maintain detailed notes and screenshots throughout your learning journey

## 📁 Repository Structure

Each phase folder contains:
- Detailed markdown notes for each topic
- Practical commands and examples
- Self-assessment quizzes
- References and additional resources

## 🚀 Getting Started

1. Clone this repository
2. Set up your lab environment following `09-Practical-Labs/01-Lab-Setup.md`
3. Progress through each phase sequentially
4. Complete all practical exercises
5. Document your findings

## 📝 License

This educational content is provided for learning purposes only. Always practice ethical hacking principles.