# Topic 01 — Windows Architecture

> **Beginner Level** | **GitHub Note 01**

---

## 1. What is Windows?

Microsoft Windows is an operating system (OS) developed by Microsoft. It acts as an interface between the computer hardware and the applications that users run. Without an operating system, users would have to interact with hardware directly, which would be extremely difficult for normal computer usage.

Windows manages all the important resources of a computer, including the CPU, RAM, storage devices, keyboard, mouse, network adapters and other hardware components. It also provides an environment where applications such as browsers, text editors, games and security tools can run.

For example, when you open Google Chrome on your Windows computer, Windows provides the memory, CPU time, network access and other resources required by Chrome. Windows also controls how Chrome interacts with the hardware and other parts of the operating system.

In simple words, Windows is the manager of your computer. It manages hardware, software, users, files, memory, processes and security.

---

## 2. What is Windows Architecture?

Windows Architecture refers to the internal design and structure of the Windows operating system. It explains how different components of Windows work together to manage hardware, execute applications, control memory, manage processes and protect the system.

Windows is not a single program. It contains many components, and each component performs a specific responsibility. Some components work in User Mode, while others work in Kernel Mode. Applications use operating system services to request resources, and the Windows kernel-side components manage access to those resources.

For example, when you open a file, Windows needs to check whether you have permission to access it, communicate with the storage device and return the file's contents to the application. Different Windows components work together to complete this operation.

Understanding Windows Architecture is important because it helps us understand how applications run, how the operating system manages hardware, where security controls exist and how attackers may try to abuse weaknesses.

---

## 3. Main Components of Windows Architecture

At a high level, Windows architecture can be understood through two important areas:

- **User Mode**
- **Kernel Mode**

Let's understand the major components one by one.

---

### A. User Mode

User Mode is the area where normal applications and many Windows system processes run. Applications such as Chrome, Notepad, Microsoft Word and PowerShell normally operate in User Mode.

User Mode provides an isolated environment for applications. An application cannot directly access all system memory or freely control hardware. Instead, it requests operating system services through approved interfaces.

For example, when you open Notepad and save a text file, Notepad does not directly control the hard drive. It requests Windows to save the file. Windows checks the request, permissions and required operations before completing the action.

This isolation is important for security. If an ordinary application crashes, it normally does not crash the entire operating system.

---

### B. Kernel Mode

Kernel Mode is the highly privileged execution mode of Windows. Important operating system components, such as the Windows kernel, executive components and device drivers, operate here.

Kernel Mode components have access to system memory and hardware-related resources with very high privileges. They are responsible for important operations such as memory management, process scheduling, device communication and low-level system control.

For example, when an application needs to read data from a storage device, Windows uses kernel-mode components and device drivers to communicate with the hardware.

Kernel Mode is highly sensitive because a serious error in a kernel-mode component can cause the entire system to crash.

---

### C. Windows Executive

The Windows Executive is a collection of important operating system components that provide core management services. It operates in Kernel Mode and helps manage resources used by the entire system.

Some of its important components include:

- **Object Manager:** Manages Windows objects, such as processes, threads and other system resources.
- **Memory Manager:** Manages virtual memory and physical memory.
- **Process Manager:** Supports process and thread management.
- **I/O Manager:** Manages input and output operations between applications and devices.
- **Security Reference Monitor:** Enforces security checks when access to protected resources is requested.
- **Cache Manager:** Manages file-system caching to improve performance.

For example, when an application requests access to a protected file, Windows security mechanisms check whether the application or user has the required permissions.

---

### D. Windows Kernel

The Windows Kernel is a core component of the operating system. It handles low-level operations such as thread scheduling, interrupt handling and synchronization.

It works closely with the Windows Executive and provides the foundation for important operating system operations.

**One important distinction:** The term Windows Kernel refers to a component, while Kernel Mode refers to a privileged CPU execution mode. They are related, but they are not the same thing.

---

### E. Device Drivers

A device driver is software that allows Windows to communicate with a hardware device or provide support for a particular device interface.

Different hardware devices require appropriate drivers. For example, a graphics driver helps Windows communicate with a graphics card, while a network adapter driver helps Windows communicate with a network interface.

Without the correct driver, a hardware device may not work properly or may not be recognized by Windows.

From a cybersecurity perspective, outdated or vulnerable drivers can create security risks because many drivers operate with Kernel Mode privileges.

---

### F. Hardware Abstraction Layer (HAL)

HAL stands for Hardware Abstraction Layer. It provides a common interface between certain low-level Windows components and the underlying hardware platform.

Its purpose is to hide some hardware-specific details from the rest of the operating system. This makes it easier for Windows to support different hardware platforms without requiring every operating system component to understand every hardware detail.

---

### G. System Processes and Services

Windows also contains special system processes and background services that help the operating system function.

For example, Windows uses processes such as `smss.exe`, `csrss.exe`, `services.exe` and `winlogon.exe` for important system activities.

Windows services can perform background tasks such as networking, updates, event logging and other system functions.

We will study processes and services separately in **Topic 06**.

---

## 4. How Do These Components Work Together?

Let's understand this with a real-world example.

Suppose you open Google Chrome and visit a website.

1. **User Mode:** Chrome runs as an application in User Mode.
2. **System Request:** Chrome requests Windows to perform operations such as accessing network resources.
3. **Windows Executive:** Operating system components manage the required resources and I/O operations.
4. **Kernel:** The kernel handles low-level operations and coordinates system activities.
5. **Device Driver:** The network adapter driver communicates with the network hardware.
6. **Hardware:** The network adapter sends and receives network data.

The response travels back through the operating system components to the application.

This is a simplified example. Actual Windows operations involve several components working together, and not every application request follows exactly the same path.

---

## 5. Windows Architecture — Simplified Diagram

Remember this basic structure:

```text
┌─────────────────────────────────────────┐
│               USER MODE                 │
├─────────────────────────────────────────┤
│                                         │
│   Applications                          │
│   Chrome, Notepad, PowerShell           │
│                                         │
├─────────────────────────────────────────┤
│                                         │
│   Windows System Processes              │
│   Services and Applications             │
│                                         │
└────────────────────┬────────────────────┘
                     │
                     │
          System Calls / APIs
                     │
                     │
┌────────────────────▼────────────────────┐
│              KERNEL MODE                │
├─────────────────────────────────────────┤
│                                         │
│   Windows Executive                     │
│    • Memory Manager                     │
│    • I/O Manager                        │
│    • Object Manager                     │
│    • Security Reference Monitor         │
│                                         │
├─────────────────────────────────────────┤
│                                         │
│   Windows Kernel                        │
│                                         │
├─────────────────────────────────────────┤
│                                         │
│   Device Drivers                        │
│                                         │
├─────────────────────────────────────────┤
│                                         │
│   Hardware Abstraction Layer (HAL)      │
│                                         │
└────────────────────┬────────────────────┘
                     │
                     │
┌────────────────────▼────────────────────┐
│                HARDWARE                 │
├─────────────────────────────────────────┤
│                                         │
│   CPU  │  RAM  │  SSD  │  Network       │
│                                         │
└─────────────────────────────────────────┘
```

This is a simplified learning diagram, not a complete internal Windows architecture specification.

---

## 6. Why Is Windows Architecture Important in Cybersecurity?

As a penetration tester, you need to understand how Windows works internally because most corporate environments use Windows computers and Windows Server systems.

For example, suppose an attacker gains access to a normal Windows user account. Understanding Windows Architecture helps a security professional understand what that account can access, what security boundaries protect the system and why additional privileges may be required to perform sensitive operations.

There are several important security areas related to Windows Architecture:

- **Privilege Levels:** Understand why Administrator and SYSTEM privileges are different from normal user privileges.
- **Process Security:** Understand how Windows creates and manages processes.
- **Memory Protection:** Understand why applications cannot freely access protected system memory.
- **Driver Security:** Understand why vulnerable drivers can create serious security risks.
- **Access Control:** Understand how Windows checks permissions before allowing access to protected resources.

Later, when we study **Windows privilege escalation** and **Active Directory attacks**, these concepts will become very useful.

---

## 7. Practical Learning — Explore Your Windows Architecture

Now let's explore your own Windows machine.

Open **CMD** or **PowerShell** and run these commands:

| Command | Purpose |
|---------|---------|
| `systeminfo` | Displays system configuration information |
| `msinfo32` | Opens System Information |
| `taskmgr` | Opens Task Manager |
| `services.msc` | Opens Windows Services |
| `driverquery` | Lists installed device drivers |
| `Get-ComputerInfo` | Displays detailed computer information |

### Try These Exercises

1. Open `msinfo32` and find your Windows version, processor and installed RAM.
2. Open Task Manager and explore the **Processes** and **Details** tabs.
3. Find **System** and **Registry** processes in Task Manager.
4. Open `services.msc` and explore running and stopped services.
5. Run `driverquery` and observe the installed drivers.

> ⚠️ **Don't change or disable any system services or drivers during this exercise.**

---

## 8. Important Concepts to Remember

| Term | Easy Explanation |
|------|------------------|
| **Operating System** | Software that manages the computer |
| **Windows Architecture** | Internal structure of Windows |
| **User Mode** | Environment where applications normally run |
| **Kernel Mode** | Privileged environment for core OS components |
| **Windows Kernel** | Core component handling low-level operations |
| **Windows Executive** | Collection of core resource management components |
| **Device Driver** | Software that allows Windows to communicate with devices |
| **HAL** | Hardware Abstraction Layer |
| **System Process** | Process used for important OS activities |
| **Windows Service** | Background program providing a system or application function |

---

## 9. GitHub Documentation

Our first file will be:

```
01-Windows-Fundamentals/01-Windows-Architecture.md
```

We will publish the complete educational notes with diagrams, practical commands, examples and references after completing our topic review.

I've also surfaced the GitHub integration option so we can publish and maintain the notes directly in your repository once you connect it. Until then, we can prepare the Markdown files here.

---

## 10. Self-Assessment — Before Moving Forward

> **Bro, I don't want you to just read and move forward. I want you to understand the concepts.**

### Windows Architecture Quiz

**0/4 answered**

---

**Q1. What is the main purpose of Windows Architecture?**

- [ ] To design the desktop wallpaper
- [x] To explain how Windows components work together
- [ ] To install applications automatically

---

**Q2. Where do normal applications such as Chrome generally run?**

- [x] User Mode
- [ ] Kernel Mode
- [ ] BIOS Mode

---

**Q3. What is the main responsibility of a device driver?**

- [ ] Create user accounts
- [x] Communicate with hardware devices
- [ ] Manage website passwords

---

**Q4. What is the Windows Executive?**

- [x] A collection of core operating system management components
- [ ] A web browser
- [ ] A Windows user account

---

### Answer Key

| Question | Correct Answer |
|----------|----------------|
| Q1 | To explain how Windows components work together |
| Q2 | User Mode |
| Q3 | Communicate with hardware devices |
| Q4 | A collection of core operating system management components |

---

## Next Topic

➡️ **Topic 02 — Kernel, User Mode and Kernel Mode**

---

## References

- Microsoft Windows Internals Documentation
- TryHackMe — Windows Fundamentals
- Microsoft Learn — Windows Architecture

---

*Phase 01 — Windows Fundamentals | Topic 01 Complete*
