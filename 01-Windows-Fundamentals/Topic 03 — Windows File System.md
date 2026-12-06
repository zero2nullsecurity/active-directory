# Topic 03 — Windows File System

> **Beginner to Intermediate** | **GitHub Note 03**

---

**Learning objective:** Is topic ke end tak tum samajh paoge ki Windows files ko kaise store aur organize karta hai, folders aur directories kaise work karte hain, file systems kya hote hain, NTFS kya hai, Windows system folders ka purpose kya hai aur penetration testing mein file-system knowledge kyun important hai.

---

## 1. What is a File System?

A File System is a method used by an operating system to organize, store, manage and retrieve data from a storage device such as an HDD, SSD or USB drive.

Whenever you save a document, download a picture, install software or create a folder, Windows needs a way to organize that information on the storage device. A file system provides the structure and rules that make this possible.

Without a file system, Windows would not have an organized way to identify where files are stored, how large they are, who owns them or how to retrieve their contents.

For example, suppose you download a PDF file named `Networking.pdf` and save it inside the Documents folder. Windows uses the file system to store the file's data, maintain its name and location, and retrieve it whenever you open it.

A file system also maintains information about files, such as their size, timestamps, attributes and permissions, depending on the file system being used.

In simple words, a file system is the system that helps Windows organize and manage files and folders on a storage device.

---

## 2. What is a File?

A file is a named collection of data stored on a storage device. It can contain different types of information, such as text, images, videos, audio, application instructions or configuration data.

For example, `notes.txt` contains text, `photo.jpg` contains image data, and `setup.exe` contains executable program data.

Windows uses file names and file extensions to help identify and work with different file types. A file extension is usually the part that comes after the last dot in a filename.

**Examples:**

| File name | Extension | Common purpose |
|-----------|-----------|----------------|
| `notes.txt` | `.txt` | Plain text |
| `report.pdf` | `.pdf` | Documents |
| `photo.jpg` | `.jpg` | Images |
| `setup.exe` | `.exe` | Executable program |
| `script.ps1` | `.ps1` | PowerShell script |
| `config.json` | `.json` | Structured configuration data |
| `data.csv` | `.csv` | Tabular data |

One important thing to understand is that a file extension does not guarantee the actual contents of a file. Renaming `photo.jpg` to `photo.exe` does not convert an image into an executable program.

---

## 3. What is a Directory or Folder?

A directory is a structure used by a file system to organize files and other directories. In Windows, users generally call directories folders.

A folder helps you group related files together instead of keeping everything in one location.

For example, you might create a folder named `CyberSecurity` and place separate folders inside it for `Networking`, `Linux`, `Windows` and `Active Directory`.

This creates a hierarchical structure, where one folder can contain other folders and files.

```text
C:\
│
├── Users\
│   └── Student\
│       ├── Desktop\
│       ├── Documents\
│       ├── Downloads\
│       └── Pictures\
│
├── Windows\
│
├── Program Files\
│
└── Program Files (x86)\
```

Here, `C:\` is the root of the C: volume. The folders inside it organize different types of data.

A directory structure makes files easier to find, manage, protect and back up.

---

## 4. What is a File Path?

A file path is the location used to identify a file or folder within a file system.

Windows uses paths to locate files and directories. A path can include a drive letter, folder names, subfolders and the final filename.

For example:

```text
C:\Users\Student\Documents\notes.txt
```

Let's break it down:

| Part | Meaning |
|------|---------|
| `C:\` | Drive root |
| `Users` | User accounts directory |
| `Student` | User profile directory |
| `Documents` | Documents folder |
| `notes.txt` | File name |

There are two important types of paths.

**Absolute Path:** An absolute path identifies the complete location of a file or folder from its root.

Example:

```text
C:\Users\Student\Documents\notes.txt
```

**Relative Path:** A relative path identifies a location in relation to the current working directory.

Suppose your current directory is:

```text
C:\Users\Student
```

Then this relative path:

```text
Documents\notes.txt
```

points to:

```text
C:\Users\Student\Documents\notes.txt
```

Understanding file paths is important because Windows commands, scripts, applications and security tools frequently use them to access files and folders.

---

## 5. What is a Drive in Windows?

A drive is a storage location that Windows can access. It may represent a physical storage device, a partition, a logical volume or a mapped network location.

Windows commonly uses drive letters such as `C:`, `D:` and `E:` to identify mounted volumes.

For example, your computer may have a 512 GB SSD divided into two partitions. Windows might display them as:

- `C:` — Windows operating system and applications.
- `D:` — Personal files and other data.

However, a drive letter does not necessarily represent a separate physical disk. Two drive letters can refer to different partitions on the same physical SSD.

Windows also supports network drives, where a remote shared folder can be mapped to a drive letter.

> **Remember:** Physical disk, partition, volume and drive letter are related concepts, but they are not exactly the same thing.

---

## 6. What is a File System Volume?

A volume is a logical storage area that Windows can format with a file system and use to store files.

For example, when you format a partition as NTFS, Windows creates an NTFS file-system structure on that volume.

A volume can be backed by a partition, or it can use more complex storage arrangements such as Storage Spaces.

The volume provides the logical storage area where files and directories are maintained.

This distinction is important:

- **Physical disk:** The actual storage hardware.
- **Partition:** A defined region of a disk.
- **Volume:** A logical storage unit available to Windows.
- **File system:** The structure used to organize data within the volume.
- **Drive letter:** A name Windows may assign to a mounted volume.

---

## 7. Types of File Systems Used in Windows

Windows supports different file systems. Each file system has its own features, limitations and use cases.

The most important file systems you should understand are **NTFS**, **FAT32**, **exFAT** and **ReFS**.

---

### A. NTFS (New Technology File System)

NTFS is the primary file system used by modern Windows installations. It was developed by Microsoft and provides features such as file permissions, encryption support, compression, journaling, large-volume support and file-system metadata management.

NTFS is especially important in enterprise environments because it supports access control. Administrators can define which users or groups are allowed to read, write, modify or delete files and folders.

For example, imagine a company has an HR folder containing employee records. Using NTFS security permissions, the administrator can allow HR employees to access the folder while restricting access for other users.

NTFS also supports advanced features such as Alternate Data Streams (ADS), hard links, symbolic links, file compression and the Master File Table (MFT).

We will study NTFS permissions in detail in **Topic 04**. For now, remember that NTFS is the most important file system for Windows security and Active Directory environments.

---

### B. FAT32 (File Allocation Table 32)

FAT32 is an older file system that is still supported by Windows and many other operating systems. It is commonly found on USB drives and removable storage devices because it offers broad compatibility.

However, FAT32 has some limitations. Its maximum individual file size is **4 GB**, which means you cannot store a single file larger than 4 GB on a FAT32 volume.

For example, suppose you have an 8 GB video file. Even if your USB drive has enough free storage, FAT32 cannot store that file as one individual file.

FAT32 also does not provide the same built-in file permission and security features as NTFS.

---

### C. exFAT (Extended File Allocation Table)

exFAT is a file system developed by Microsoft mainly for flash storage devices such as USB drives and SD cards.

It was designed to overcome some limitations of FAT32, especially the 4 GB individual file-size limit. It supports much larger files and is useful when transferring large videos, backups and other files between different operating systems.

For example, if you want to transfer a 10 GB video file between Windows and a compatible macOS device, exFAT can be a suitable choice.

Unlike NTFS, exFAT does not provide the same Windows NTFS security permission system.

---

### D. ReFS (Resilient File System)

ReFS is a Microsoft file system designed to improve data integrity, resilience and reliability in supported Windows environments.

It is mainly used in certain Windows Server and enterprise storage scenarios. ReFS includes features designed to detect and help protect against data corruption.

For example, an organization that stores large amounts of important data may use ReFS in a supported storage environment to improve data integrity.

ReFS is not a general replacement for NTFS in every situation. It has different feature support and limitations, so the appropriate file system depends on the workload.

---

### File System Comparison

| Feature | NTFS | FAT32 | exFAT | ReFS |
|---------|------|-------|-------|------|
| Modern Windows support | Yes | Yes | Yes | Supported editions |
| File permissions (NTFS ACLs) | Yes | No | No | Different support model |
| Individual file over 4 GB | Yes | No | Yes | Yes |
| Journaling | Yes | No | No | Different resilience mechanisms |
| Typical use | Windows system and data | Older USB drives | Flash storage | Enterprise storage |
| Advanced data integrity | Yes, with features | Limited | Limited | Major design focus |

> **Remember:** For Windows administration and Active Directory security, **NTFS** is your highest priority.

---

## 8. Important Windows System Directories

Windows contains several important directories. These directories store operating system files, applications, user data, temporary files and configuration information.

As a Windows administrator or penetration tester, you should understand the purpose of these locations.

---

### A. C:\Windows

The `C:\Windows` directory contains important Windows operating system files. It includes system components, configuration files, libraries, drivers and other files required for Windows to operate.

For example, Windows uses files stored in this directory during startup and normal operation.

You should not randomly delete or modify files inside this directory because doing so can damage the operating system.

---

### B. C:\Windows\System32

The `System32` directory contains many important Windows system files, including executable files, DLL libraries and system utilities.

For example, `cmd.exe` and `services.exe` are commonly located in this directory.

System32 is a critical Windows location because many operating system functions depend on the files stored inside it.

**Pentesting relevance:** Security professionals sometimes inspect this directory to understand system binaries, executable permissions and potentially vulnerable software components.

---

### C. C:\Windows\SysWOW64

The `SysWOW64` directory is used by 64-bit Windows to support many 32-bit applications.

The name can be confusing. On 64-bit Windows, `System32` generally contains 64-bit system components, while `SysWOW64` contains many 32-bit system components.

This arrangement exists because Windows supports older 32-bit applications through its WOW64 compatibility environment.

---

### D. C:\Program Files

This directory is commonly used to store installed applications on Windows.

For example, when you install a 64-bit application, Windows may store its files inside:

```text
C:\Program Files\
```

Applications installed here may contain executable files, libraries, configuration files and supporting resources.

---

### E. C:\Program Files (x86)

This directory is commonly used to store 32-bit applications on 64-bit Windows.

For example, if you install a 32-bit application on a 64-bit Windows system, its files may be placed inside:

```text
C:\Program Files (x86)\
```

This separation helps Windows support both 32-bit and 64-bit applications.

---

### F. C:\Users

The `C:\Users` directory contains user profile folders.

Each local or domain user who has a profile on the computer generally has a corresponding profile directory.

For example:

```text
C:\Users\Student\
```

This folder may contain `Desktop`, `Documents`, `Downloads`, `Pictures` and other personal user data.

When a domain user logs in to a Windows computer for the first time, Windows generally creates a local profile for that user.

---

### G. C:\ProgramData

The `C:\ProgramData` directory stores application data that is shared across users of the computer.

For example, an installed application may store machine-wide configuration or shared data in this directory.

Unlike a user's personal AppData directory, ProgramData is designed for data that may be used by multiple users.

---

### H. Temporary Directories

Windows and applications use temporary directories to store temporary files.

Common locations include:

```text
C:\Windows\Temp
```

And user-specific temporary storage, often accessible through:

```powershell
$env:TEMP
```

Temporary files may be created during software installation, application execution and system operations.

From a security perspective, administrators should review permissions and application behavior in temporary locations because poorly configured applications may create security risks.

---

### Quick Directory Reference

| Directory | Main purpose |
|-----------|--------------|
| `C:\Windows` | Windows operating system files |
| `C:\Windows\System32` | Important system components |
| `C:\Windows\SysWOW64` | 32-bit compatibility components on 64-bit Windows |
| `C:\Program Files` | Common location for 64-bit applications |
| `C:\Program Files (x86)` | Common location for 32-bit applications |
| `C:\Users` | User profiles and personal data |
| `C:\ProgramData` | Shared application data |
| `C:\Windows\Temp` | System temporary files |

---

## 9. What is File Metadata?

File Metadata is information about a file rather than the actual contents of the file.

Whenever Windows manages a file, it maintains information that helps identify and organize that file.

For example, if you create a text file named `notes.txt`, Windows can maintain its name, size, timestamps, attributes and security information.

Important types of file metadata include:

- **File name:** The name assigned to the file.
- **File size:** The amount of data stored in the file.
- **Creation time:** When the file was created, where that timestamp is maintained.
- **Modification time:** When the file's content was last modified.
- **Access time:** Information about when the file was accessed, subject to Windows and file-system settings.
- **Attributes:** Properties such as Hidden, Read-only and System.
- **Security information:** Access-control information associated with the file.

For example, a penetration tester investigating a Windows system may examine file metadata to understand when files were created or modified and whether important files have unexpected attributes.

> **Remember** that timestamps can sometimes be changed, and last-access timestamp updates may be disabled or delayed. Therefore, metadata should not be treated as perfect evidence of user activity.

---

## 10. What is the Master File Table (MFT)?

The Master File Table, commonly called **MFT**, is a central structure used by the NTFS file system to maintain records about files and directories on an NTFS volume.

When a file is created on an NTFS volume, NTFS maintains a corresponding file record in the MFT. This record contains information about the file, including its name, attributes, timestamps and references to where its data is stored.

The MFT is important because NTFS uses it to organize and locate file information.

For example, suppose you create a file called:

```text
C:\Users\Student\Documents\report.txt
```

NTFS maintains a file record containing information associated with that file. The record helps the file system locate and manage the file's data and metadata.

The MFT is also important in digital forensics because investigators can examine NTFS metadata to understand file-system activity.

> **Important:** The MFT does not necessarily store the entire contents of every file. Small files may sometimes be stored directly within their MFT records, while larger files generally have their data stored separately.

---

## 11. What are File Attributes?

File attributes are properties that describe certain characteristics of a file or directory.

Windows uses attributes to indicate how files should be treated by the operating system and applications.

For example, a file marked as **Read-only** is intended to prevent ordinary modifications through applications that respect that attribute. A **Hidden** file is normally not displayed in File Explorer's standard view.

Common Windows file attributes include:

| Attribute | Meaning |
|-----------|---------|
| Read-only (R) | Indicates the file is marked as read-only |
| Hidden (H) | Marks the file as hidden |
| System (S) | Marks the file as a system file |
| Archive (A) | Indicates the file has been changed since the archive attribute was last cleared |
| Directory (D) | Indicates a directory |
| Normal (N) | Indicates no other attributes are set |

You can view file attributes using CMD:

```cmd
attrib
```

You can also use PowerShell:

```powershell
Get-Item .\notes.txt -Force |
Select-Object Name, Attributes
```

> **Important:** Hidden and System attributes do not provide strong security protection. They mainly affect how files are displayed and treated. Actual access protection depends on security controls such as NTFS permissions.

---

## 12. What is File Allocation?

File allocation is the method used by a file system to organize and keep track of where file data is stored on a storage device.

When you save a file, the file system needs to identify which storage locations contain its data. It also needs to keep track of which locations are available for storing new files.

For example, suppose you save a 500 MB video on your SSD. The file system allocates storage space for the video and maintains information about where its data is stored.

The file system also manages free space so that new files can be saved without overwriting data belonging to other files.

Different file systems use different internal methods to manage storage allocation. NTFS uses structures such as the Master File Table and allocation information to manage files.

---

## 13. What is Journaling in NTFS?

Journaling is a feature that helps a file system maintain consistency when unexpected interruptions occur, such as a sudden power failure or system crash.

NTFS uses a transaction log called `$LogFile` to record certain file-system metadata operations before they are committed. This helps NTFS recover its metadata structures into a consistent state after an unexpected interruption.

For example, suppose Windows is updating file-system metadata when your computer suddenly loses power. When the system starts again, NTFS can use its transaction log to help recover the file-system structure.

Journaling does not mean that every file's contents are automatically backed up. It primarily helps protect file-system consistency.

> **Remember:** Journaling and backup are different. Journaling helps recover file-system metadata consistency, while backups help restore data that has been lost or damaged.

---

## 14. What are Hidden Files and System Files?

Windows supports hidden and system file attributes. These attributes help control how files appear in normal File Explorer views.

A **Hidden** file is generally not displayed when File Explorer is configured to hide hidden items. A **System** file is marked as an important operating system-related file and is normally hidden by default.

For example, some configuration files and operating system files may have Hidden or System attributes.

You can display hidden items in File Explorer using:

1. Open File Explorer.
2. Select View.
3. Open Show.
4. Enable Hidden items.

To inspect protected operating system files, Windows also provides a separate option called **Hide protected operating system files**. Keep this setting enabled unless you have a specific reason to change it.

> **Security point:** A hidden file is not a protected file. Anyone with sufficient access can still locate it using appropriate commands. Security depends on permissions and other protection mechanisms, not simply on hiding a file.

---

## 15. What is a UNC Path?

UNC stands for **Universal Naming Convention**. It is a standard format used to identify shared network resources in Windows.

A UNC path usually follows this structure:

```text
\\ServerName\ShareName\Folder\File
```

For example:

```text
\\FILESERVER\Shared\Reports\report.pdf
```

Let's understand the components:

- `FILESERVER`: Name of the computer hosting the shared resource.
- `Shared`: Name of the shared folder.
- `Reports`: A directory inside the shared folder.
- `report.pdf`: The file being accessed.

UNC paths are important in corporate environments because employees often access files stored on central file servers rather than keeping everything on their individual computers.

In Active Directory environments, shared folders may be accessed by domain users according to their assigned permissions.

For a penetration tester, understanding UNC paths helps when assessing Windows network shares, file-server access and shared-resource permissions.

---

## 16. What are Alternate Data Streams (ADS)?

Alternate Data Streams (ADS) are a feature of the NTFS file system that allows additional data to be associated with an existing file.

A normal file has its main data stream, but NTFS can also maintain named alternate streams.

For example, Windows may store downloaded-file security information in a named stream called `Zone.Identifier`.

This can help Windows identify that a file originated from an external location, such as the internet.

You can inspect a file's streams using PowerShell:

```powershell
Get-Item .\downloaded-file.exe -Stream *
```

This feature is important in cybersecurity because alternate streams may not be visible in ordinary File Explorer views. Security professionals and forensic investigators may inspect them when examining suspicious files.

> **Remember:** ADS is a legitimate NTFS feature. Its existence alone does not mean that a file is malicious.

---

# 17. Difference Between Hard Links and Symbolic Links

NTFS is a file system used by Windows. It supports two types of links called **Hard Links** and **Symbolic Links**.

Both links allow us to access a file using different names or paths. However, they work in different ways.

Before understanding the difference, let's understand each one with a simple example.

---

## 1. What is a Hard Link?

A Hard Link is another name for an existing file. It does not create a separate copy of the file. Instead, it points to the same file record and data on the disk.

This means that the original file and its hard link share the same content.

**Example:**

Suppose you have a file named `hello.txt`.

```text
C:\Data\hello.txt
```

Now, you create a hard link named `hello1.txt`.

```cmd
mklink /H C:\Backup\hello1.txt C:\Data\hello.txt
```

Now you have two file names:

```text
C:\Data\hello.txt
C:\Backup\hello1.txt
```

Both names access the same underlying file data.

### How does it work?

Suppose `hello.txt` contains:

```text
Hello Bro!
I am learning Windows.
```

Now, you open `hello1.txt` and change its content to:

```text
Hello Bro!
I am learning Windows PrivEsc.
```

When you open `hello.txt`, you will also see the updated content.

**Why?**

Because both names point to the same underlying file data. They are not two separate copies.

### What happens if you delete the original file?

Suppose you delete `hello.txt`.

```cmd
del C:\Data\hello.txt
```

Now:

```text
C:\Data\hello.txt       Deleted
C:\Backup\hello1.txt    Still available
```

You can still open `hello1.txt` and access the file data.

This happens because the file data remains available as long as at least one hard link still exists.

### Important points about Hard Links

- A hard link does not create a separate copy of the file.
- Multiple hard links can access the same file data.
- Changes made through one hard link are visible through the others.
- Deleting one hard link does not delete the data if another hard link exists.
- Hard links must be created on the same NTFS volume.
- Ordinary user-created hard links generally cannot be created for directories.

---

## 2. What is a Symbolic Link?

A Symbolic Link, also called a **Symlink**, is a special file-system object that points to the path of another file or folder.

You can think of it as a shortcut that helps you access a file or folder from another location.

Unlike a hard link, a symbolic link does not directly act as another name for the same underlying file record. It stores a reference to the target path.

**Example:**

Suppose you have a folder:

```text
C:\Data\MyFolder
```

Inside this folder, you have:

```text
hello.txt
```

Now, you create a symbolic link:

```cmd
mklink C:\Backup\hello.txt C:\Data\MyFolder\hello.txt
```

Now you can access the target file using two paths:

```text
Original:
C:\Data\MyFolder\hello.txt

Symbolic Link:
C:\Backup\hello.txt
```

When you open the symbolic link, Windows follows its target path and accesses the original file.

### How does it work?

Suppose the original file contains:

```text
Hello Bro!
I am learning Windows.
```

You open the symbolic link and change the content to:

```text
Hello Bro!
I am learning Windows PrivEsc.
```

When you open the original file, you will also see the updated content.

**Why?**

Because the symbolic link takes you to the target file. You are changing the actual target file, not creating a separate copy.

### What happens if you delete the original file?

Suppose you delete the original file:

```text
C:\Data\MyFolder\hello.txt
```

Now the symbolic link still exists:

```text
C:\Backup\hello.txt
```

But when you open it, it may not work.

**Why?**

Because the symbolic link points to a path where the original file no longer exists. This is called a **Broken Symbolic Link**.

### Important points about Symbolic Links

- A symbolic link points to another file or folder path.
- It works like a shortcut to the target.
- You can create symbolic links for files and directories.
- It can point to targets on different volumes.
- If the target is deleted or moved, the link may become broken.
- Changes made through the symbolic link usually affect the target file.

---

## 3. Difference Between Hard Link and Symbolic Link

| Feature | Hard Link | Symbolic Link |
|---------|-----------|---------------|
| Meaning | Another name for the same file | A link that points to another path |
| Points to | Same underlying file record | Target path |
| Creates a separate copy? | No | No |
| Can link directories? | Generally No | Yes |
| Can work across drives? | No | Yes |
| Changes to content | Visible through all hard links | Usually affect the target file |
| If one link is deleted | Other hard links still work | Target remains if the symlink is deleted |
| If original file is deleted | Other hard links still work | Link may become broken |
| Main purpose | Give one file multiple names | Access a file or folder from another location |

---

## 4. Simple Real-Life Example

Imagine you have one book.

**Hard Link:** You put two different labels on the same book. Both labels help you find the same book. If you remove one label, the other label can still help you find it.

**Symbolic Link:** You write the book's location on a piece of paper. The paper tells you where the book is kept. If someone removes the book from that location, the paper may no longer help you find it.

---

## Hard Link vs Symbolic Link – Visual Understanding

### Hard Link

```text
        Same File Data

hello.txt          hello1.txt

Both names access the same underlying file data.
```

### Symbolic Link

```text
hello-link.txt
       │
       │  Symbolic Link
       │
       ▼
Points to target path
       │
       ▼
C:\Data\hello.txt
       │
       ▼
   Target File
```

---

## 5. Why Are Hard Links and Symbolic Links Used?

Both links are useful in Windows because they help us access files and folders from different locations without creating unnecessary copies.

### Hard Links are useful when:

- You want the same file to have multiple names.
- You want to access the same file from different folders.
- You want the file data to remain available even if one of its names is deleted.

### Symbolic Links are useful when:

- You want to access a folder from another location.
- An application expects a file or folder at a particular path.
- You want to create a link between different drives.
- You want to organize files without moving the original data.

---

## 6. Security Importance

Hard Links and Symbolic Links are also important in Windows security.

When studying Windows Privilege Escalation, we need to understand how Windows handles file paths, permissions and links.

For example, a symbolic link may point to a sensitive file or folder. If an application does not properly check the link's target and permissions, it may access an unintended location.

This is why security researchers check how applications handle symbolic links and file paths.

---

## 7. Final Summary

Remember these simple definitions:

- **Hard Link:** Multiple names that point to the same underlying file data.
- **Symbolic Link:** A special link that points to another file or folder path.
- **Hard Link:** If one name is deleted, other hard links can still access the data.
- **Symbolic Link:** If the target is deleted or moved, the link may become broken.

---

## 18. Practical Lab — Explore Windows File System

Now let's perform hands-on exercises on your own Windows computer.

You can use CMD or PowerShell. We will only inspect your system and create our own test files. We will not modify protected Windows files.

---

### Exercise 1 — Explore your drives

Open PowerShell and run:

```powershell
Get-PSDrive -PSProvider FileSystem
```

This displays file-system drives available to PowerShell.

Now run:

```powershell
Get-Volume
```

This displays information about available volumes, such as drive letters, file systems and volume sizes.

Observe whether your C: drive uses NTFS.

---

### Exercise 2 — Explore Windows directories

Run:

```powershell
Get-ChildItem C:\
```

This displays the files and directories inside your C: drive's root directory.

To explore the Windows directory:

```powershell
Get-ChildItem C:\Windows
```

To explore your user profile:

```powershell
Get-ChildItem $env:USERPROFILE
```

---

### Exercise 3 — Create your own directory structure

Let's create a practice folder for our Active Directory learning.

```powershell
New-Item -ItemType Directory -Path "C:\AD-Learning"
```

Create three subdirectories:

```powershell
New-Item -ItemType Directory -Path "C:\AD-Learning\Notes"
New-Item -ItemType Directory -Path "C:\AD-Learning\Labs"
New-Item -ItemType Directory -Path "C:\AD-Learning\Screenshots"
```

Your folder structure should look like this:

```text
C:\
└── AD-Learning\
    ├── Notes\
    ├── Labs\
    └── Screenshots\
```

---

### Exercise 4 — Create and inspect a file

Run:

```powershell
New-Item -ItemType File `
-Path "C:\AD-Learning\Notes\windows.txt"
```

Add some text:

```powershell
Set-Content `
-Path "C:\AD-Learning\Notes\windows.txt" `
-Value "Learning Windows File System"
```

Read the contents:

```powershell
Get-Content "C:\AD-Learning\Notes\windows.txt"
```

---

### Exercise 5 — Inspect file metadata

Run:

```powershell
Get-Item "C:\AD-Learning\Notes\windows.txt" |
Format-List *
```

Observe the file name, length, timestamps, attributes and other properties.

---

### Exercise 6 — Inspect hidden files

Create a test hidden file:

```powershell
New-Item -ItemType File `
-Path "C:\AD-Learning\Notes\hidden.txt"
```

Set its Hidden attribute:

```powershell
(Get-Item "C:\AD-Learning\Notes\hidden.txt").Attributes = "Hidden"
```

Now list files normally:

```powershell
Get-ChildItem "C:\AD-Learning\Notes"
```

Then show hidden files:

```powershell
Get-ChildItem "C:\AD-Learning\Notes" -Force
```

Notice the difference.

---

### Exercise 7 — Inspect NTFS file system

Run:

```powershell
Get-Volume -DriveLetter C
```

Then:

```cmd
fsutil fsinfo volumeinfo C:
```

This provides information about the volume and its file system.

---

### Exercise 8 — Explore alternate data streams

Create a test file:

```powershell
Set-Content `
-Path "C:\AD-Learning\Notes\ads-test.txt" `
-Value "Main data stream"
```

Add an alternate stream:

```powershell
Set-Content `
-Path "C:\AD-Learning\Notes\ads-test.txt" `
-Stream "ExtraData" `
-Value "Additional data"
```

List streams:

```powershell
Get-Item "C:\AD-Learning\Notes\ads-test.txt" -Stream *
```

Read the additional stream:

```powershell
Get-Content "C:\AD-Learning\Notes\ads-test.txt" -Stream "ExtraData"
```

This demonstrates how NTFS can associate additional data with a file.

---

## 19. Why is Windows File System Important in Pentesting?

As a penetration tester, you need to understand how Windows stores files, organizes directories and controls access to data.

Imagine you get access to a Windows computer during an authorized penetration test. You may need to understand where user profiles are stored, where applications are installed, where configuration files exist and how network shares are accessed.

File-system knowledge helps you investigate:

1. **Sensitive Files:** Understand where applications and users store configuration files, documents and other potentially sensitive information.

2. **Application Directories:** Identify installed applications, their supporting files and configuration locations.

3. **File Permissions:** Understand how access restrictions protect files and directories. We will study this deeply in **Topic 04**.

4. **Temporary Directories:** Understand how applications use temporary storage and why incorrect permissions can create security risks.

5. **Network Shares:** Understand UNC paths and how corporate users access shared folders.

6. **Digital Forensics:** Understand file metadata, timestamps, MFT records and alternate data streams when investigating Windows systems.

7. **Active Directory:** Understand user profiles, shared folders, server storage and file access in domain environments.

---

## Next Topic

➡️ **Topic 04 — NTFS Permissions**

---

## References

- Microsoft Windows Internals Documentation
- TryHackMe — Windows Fundamentals
- Microsoft Learn — Windows File System

---

*Phase 01 — Windows Fundamentals | Topic 03 Complete*
