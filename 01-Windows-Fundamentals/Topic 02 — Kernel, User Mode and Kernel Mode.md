# Topic 02 — Kernel, User Mode and Kernel Mode

> **Beginner to Intermediate** | **GitHub Note 02**

---

**Learning objective:** Is topic ke end tak tum samajh paoge ki Windows applications kaise execute hoti hain, Kernel kya karta hai, User Mode aur Kernel Mode mein kya difference hai aur Windows applications hardware ko directly access kyun nahi kar sakti.

---

## 1. What is a Kernel?

The Kernel is the central and most important part of an operating system. It manages communication between software and hardware and controls important system resources such as CPU, memory, processes, devices and input/output operations.

Whenever you run an application on Windows, that application needs system resources to perform its tasks. For example, a browser needs RAM to store temporary data, CPU time to execute instructions and network access to communicate with websites. The Kernel helps manage these resources and ensures that applications use them through controlled operating system interfaces.

The Kernel also handles important operations such as process scheduling, memory management, hardware communication, interrupts and synchronization. It works in a highly privileged execution environment called Kernel Mode.

In simple words, the Kernel is the core manager of the operating system. It controls access to important computer resources and helps different software components work safely together.

### Real-world example

Imagine your computer is an office building.

- Applications are employees working inside the building.
- Hardware represents the physical resources, such as computers, storage and communication equipment.
- The Kernel is responsible for managing access to those resources.
- The operating system provides the rules and interfaces employees must follow.

An employee cannot enter every restricted room whenever they want. Similarly, an ordinary application cannot freely access all hardware and protected system memory.

---

## 2. What is User Mode?

User Mode is a restricted execution environment in which normal applications and many user-space system processes run.

When you open applications such as Google Chrome, Notepad, VLC or Microsoft Word, they generally execute in User Mode. This environment limits what applications can access directly. An application cannot freely read protected kernel memory, control hardware or perform privileged CPU operations.

When an application needs a service from the operating system, it sends a request through an approved interface, such as a Windows API. If a privileged operation is required, Windows uses a system call to transfer execution into Kernel Mode.

For example, suppose you open Notepad and save a text file. Notepad needs Windows to write data to your storage device. Notepad does not directly control the SSD. Instead, it requests the operating system to perform the file operation. Windows checks the request and permissions, manages the I/O operation and returns the result.

This separation provides security and stability. If a normal application crashes, Windows can usually continue running because the application is isolated from the protected kernel environment.

> **Important:** User Mode does not mean that the user has no permissions. It means the code is executing with restricted CPU privileges. An Administrator application can still run in User Mode.

---

## 3. What is Kernel Mode?

Kernel Mode is a highly privileged CPU execution mode used by the core operating system and kernel-mode components.

Code running in Kernel Mode has access to protected system memory and can execute privileged CPU instructions. It can perform low-level operations such as managing memory, handling interrupts, controlling hardware through drivers and coordinating system resources.

The Windows Kernel, Windows Executive components and many device drivers operate in Kernel Mode.

For example, when Windows needs to communicate with a network adapter, kernel-mode components and the appropriate device driver handle the hardware-related operations.

Because Kernel Mode has extensive privileges, a serious error in a kernel-mode driver or other kernel component can affect the entire operating system. It may even cause a system crash, such as a Blue Screen of Death (BSOD).

> **Important:** Kernel Mode is an execution privilege level, whereas the Kernel is an operating system component. These two terms are related but have different meanings.

---

## 4. User Mode vs Kernel Mode — Architecture

### 📊 Visual Diagram

```text
┌─────────────────────────────────────────┐
│              USER MODE                  │
├─────────────────────────────────────────┤
│                                         │
│   Applications                          │
│   (Chrome, Notepad, etc.)               │
│                                         │
└────────────────────┬────────────────────┘
                     │
                     │  System Calls / APIs
                     │
┌────────────────────▼────────────────────┐
│             KERNEL MODE                 │
├─────────────────────────────────────────┤
│                                         │
│   Windows Kernel & Executive            │
│   Device Drivers                        │
│                                         │
└─────────────────────────────────────────┘
```

### 🔄 Flow of a Request

```text
1. Application runs in User Mode.
           │
           ▼
2. Application needs an OS service.
           │
           ▼
3. Calls appropriate Windows API.
           │
           ▼
4. System call transfers execution into Kernel Mode.
           │
           ▼
5. Kernel-mode components perform operation.
           │
           ▼
6. Result returned to application in User Mode.
```

Let's understand the flow:

1. An application runs in User Mode.
2. The application needs an operating system service.
3. It calls an appropriate Windows API.
4. If a privileged operation is needed, the system call mechanism transfers execution into Kernel Mode.
5. Kernel-mode components perform the required operation.
6. The result is returned to the application in User Mode.

For example, when Chrome requests access to a file, Windows handles the request through its system interfaces and file-system components. The exact internal execution path depends on the operation.

---

## 5. Why Does Windows Separate User Mode and Kernel Mode?

Windows separates these two modes mainly for security, stability and controlled resource access.

Imagine that every application had unrestricted access to the computer's memory and hardware. A buggy application could accidentally overwrite important operating system memory. A malicious application could also try to modify protected system resources.

To reduce these risks, Windows uses different privilege levels.

There are three major reasons for this separation:

1. **Security:** Normal applications cannot freely access protected kernel memory or execute privileged CPU instructions. They must use controlled operating system interfaces.

2. **Stability:** If an ordinary application crashes in User Mode, it generally does not crash the whole operating system. Windows can isolate the failure and continue running.

3. **Resource Management:** Applications request CPU, memory, storage and hardware resources through operating system services. Windows manages these requests instead of allowing every application to control resources independently.

### What happens if Kernel Mode did not exist?

The operating system would lose its privileged execution environment for managing hardware and protected resources. It would become much harder to enforce security boundaries and manage system resources safely.

### What happens if User Mode did not exist?

Applications would not have the same protected execution boundary. A faulty or malicious application could have much greater access to critical operating system resources. This would significantly reduce system security and stability.

---

## 6. What is a System Call?

A System Call is a controlled mechanism that allows a User Mode application to request a service from the operating system.

An application cannot directly perform every operation it needs. Some operations require privileges that normal applications do not have. System calls provide a controlled entry point for requesting these operations.

For example, when an application needs to create a process, access a file or perform certain memory operations, it can use Windows APIs that eventually invoke the required system services.

The basic process looks like this:

```text
User Mode Application
        │
        ▼
   Windows API
        │
        ▼
  System Call Interface
        │
        ▼
  Kernel Mode (privileged operation)
        │
        ▼
   Result returned to application
```

Let's take a simple example.

Suppose you create a text file using Notepad.

1. You click Save.
2. Notepad requests a file operation through Windows APIs.
3. The request reaches the operating system's system service mechanism when required.
4. Kernel-mode components process the file operation.
5. The storage device receives the necessary I/O operations through the driver stack.
6. The result is returned to Notepad.

> **One important detail:** Not every Windows API call causes a system call. Some APIs perform their work entirely in User Mode, while others eventually require a transition to Kernel Mode.

---

## 7. What are CPU Privilege Levels?

Modern CPUs provide different privilege levels that control what instructions software can execute and which resources it can access.

On x86 and x64 processors, these privilege levels are commonly called **CPU Rings**.

```text
┌─────────────────────────────────────────┐
│              Ring 0                     │
│         (Highest Privilege)             │
│      Windows Kernel & Drivers           │
├─────────────────────────────────────────┤
│              Ring 1                     │
│         (Intermediate)                  │
│         Rarely used by Windows          │
├─────────────────────────────────────────┤
│              Ring 2                     │
│         (Intermediate)                  │
│         Rarely used by Windows          │
├─────────────────────────────────────────┤
│              Ring 3                     │
│         (Lowest Privilege)              │
│      Normal Applications (User Mode)    │
└─────────────────────────────────────────┘
```

| Ring | Privilege | Typical Use |
|------|-----------|-------------|
| Ring 0 | Highest | Windows Kernel and kernel-mode code |
| Ring 1 | Intermediate | Rarely used by modern Windows |
| Ring 2 | Intermediate | Rarely used by modern Windows |
| Ring 3 | Lowest | Normal applications and user-mode code |

### Ring 0

Ring 0 is the highest privilege level in the traditional x86/x64 protection model. Windows kernel-mode code executes with this privilege. It allows access to privileged CPU instructions and protected resources.

### Ring 3

Ring 3 is the least privileged level. Normal applications such as Chrome and Notepad generally execute here. They cannot directly execute privileged instructions or freely access protected kernel memory.

### What about Ring 1 and Ring 2?

The x86 architecture provides Ring 1 and Ring 2, but modern Windows primarily uses Ring 0 and Ring 3 for its normal operating system protection model.

> **Remember:** Ring 0 and Ring 3 are CPU privilege levels. User Mode and Kernel Mode are operating system execution modes commonly associated with those levels.

---

## 8. What Happens When an Application Tries to Access Protected Memory?

Suppose a normal application tries to access Windows Kernel memory without permission.

Windows and the CPU check whether the application has permission to access that memory.
- If permission is allowed, the application can access the memory.
- If permission is not allowed, the CPU generates an error.
- Windows handles that error.
- The application may stop working or show an Access Violation error.
Example:

Suppose Chrome tries to change the internal memory of the Windows Kernel.

Windows will not allow Chrome to do this because Chrome does not have permission.

Why is this important?
- Protects important Windows data.
- Prevents applications from changing system memory.
- Keeps the operating system safe and stable.
Remember: Normal applications cannot directly access or modify protected Kernel memory without proper permission.

---

## 9. Administrator vs User Mode vs Kernel Mode

Bro, ye three concepts beginners ko aksar confuse karte hain.

**Administrator is not the same as Kernel Mode.**

Administrator is a Windows account privilege or security context. User Mode and Kernel Mode are CPU execution modes.

For example, when you open PowerShell using **Run as Administrator**, PowerShell still normally runs in User Mode. It receives an elevated security token that gives it additional permissions, but it does not automatically execute in Kernel Mode.

| Feature | Standard User | Administrator | Kernel Mode |
|---------|---------------|---------------|-------------|
| Execution mode | User Mode | User Mode | Kernel Mode |
| Privileges | Limited | Elevated | Highly privileged |
| Manage system settings | Limited | Yes | Not applicable in the same way |
| Access protected kernel memory | No | No direct access | Yes |
| Execute privileged CPU instructions | No | No | Yes |

**Example:** An Administrator can install software and manage Windows services, but an Administrator application cannot simply access all kernel memory. A kernel-mode driver operates with much higher privileges.

---

## 10. What is a Blue Screen of Death (BSOD)?

A Blue Screen of Death (BSOD) is a Windows error screen that appears when the operating system encounters a serious problem and cannot safely continue running.

One possible reason is a failure in Kernel Mode.

For example, suppose a device driver contains a serious bug and attempts an invalid memory operation. This can cause a system crash. Windows may display a stop error and create crash information for troubleshooting.

However, not every BSOD is caused by a driver. Hardware problems, memory issues and other serious system failures can also cause it.

---

## 11. Practical — Understand User Mode and Kernel Mode in Windows

Now let's explore these concepts on your own Windows machine.

### Exercise 1: Open Task Manager

1. Press `Ctrl + Shift + Esc`.
2. Open the **Details** tab.
3. Find `explorer.exe`, `notepad.exe` or your browser process.
4. Observe the process names and resource usage.

These are examples of applications running in **User Mode**.

### Exercise 2: Explore System processes

Open PowerShell and execute:

```powershell
Get-Process
```

This command displays currently running processes.

Now execute:

```powershell
Get-Process -Name System
```

The `System` process represents important system-level activity. It is not an ordinary application like Notepad.

### Exercise 3: Explore Windows drivers

Open PowerShell as Administrator:

```powershell
Get-CimInstance Win32_SystemDriver |
Select-Object Name, State, StartMode
```

This displays information about Windows system drivers.

Remember, not every listed driver is necessarily loaded into Kernel Mode at that moment.

### Exercise 4: Understand access restrictions

Open a normal PowerShell window and try:

```powershell
Get-Process -Name System
```

Observe the information returned. Some process details may be restricted depending on the process and your permissions.

> ⚠️ **Do not attempt to modify protected kernel memory or load untrusted drivers.**

---

## 12. Why Is This Topic Important for Active Directory Pentesting?

You might be thinking: Why are we learning CPU execution modes when our ultimate goal is Active Directory Pentesting?

Because Windows privilege escalation and Active Directory security are connected to understanding operating system security.

Consider these examples:

- A normal user may have limited access to system resources.
- An Administrator can perform additional system management operations.
- **SYSTEM** is a highly privileged Windows security context.
- A vulnerable kernel-mode driver may create a local privilege escalation opportunity.
- Applications and services can run under different security contexts.

Later, we will study **Windows privilege escalation**, **service misconfigurations**, **access tokens**, **permissions** and **SYSTEM privileges**.

Understanding today's topic will make those concepts much easier.

---

## Next Topic

➡️ **Topic 03 — Windows File System**

---

## References

- Microsoft Windows Internals Documentation
- TryHackMe — Windows Fundamentals
- Microsoft Learn — Windows Architecture

---

*Phase 01 — Windows Fundamentals | Topic 02 Complete*
