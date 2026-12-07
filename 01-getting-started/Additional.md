# Introduction to Linux

## 1. What is Linux?
**Linux is a free, open-source, Unix-like operating system kernel** originally created by Linus Torvalds in 1991. In everyday usage, "Linux" refers to a complete operating system built around the Linux kernel, bundled with system libraries, utilities (often from the GNU project), and applications.

---

## 2. Linux Architecture
Linux follows a layered architecture that separates user applications from direct hardware access for security and stability:

```text
+---------------------------------------------------+
|   User Applications (Browsers, Editors, Games)    |  <-- User Space
+---------------------------------------------------+
|   Shell & System Utilities (Bash, ls, grep, cp)   |
+---------------------------------------------------+
|   System Call Interface (glibc, syscalls)         |
+---------------------------------------------------+
|   Linux Kernel (Process, Memory, Device Drivers)  |  <-- Kernel Space
+---------------------------------------------------+
|   Hardware (CPU, RAM, Disk, Network Cards)        |
+---------------------------------------------------+
```

* **Hardware:** The physical components of the computer.
* **Kernel:** The core of the OS that directly manages hardware resources, CPU scheduling, memory, and I/O devices.
* **System Call Interface:** The bridge allowing user-space programs to request services from the kernel safely.
* **Shell & Utilities:** Command-line interpreters and core tools that let users interact with the OS.
* **Applications:** Software installed by the user (web servers, databases, desktop apps).

---

## 3. Linux Kernel vs. Shell
While both are central to Linux, they operate at completely different layers:

| Feature | Linux Kernel | Shell |
| :--- | :--- | :--- |
| **Role** | Core engine of the OS; manages hardware and resources. | Command interpreter; bridges the user and the kernel. |
| **Privilege Level** | Runs in **Kernel Space** (full hardware access). | Runs in **User Space** (restricted access). |
| **Interaction** | Communicates with hardware and system calls. | Reads text commands from users/scripts and executes them. |
| **Examples** | Monolithic Linux kernel (`vmlinuz`). | **Bash**, Zsh, sh, Fish. |

---

## 4. Linux Distributions (Distros)
Because Linux is open-source, different organizations package the Linux kernel with specific software managers, desktop environments, and default tools. These complete operating systems are called **distributions**.

* **Debian Family:** Known for stability and `.deb` packages (e.g., Debian, Ubuntu, Linux Mint).
* **Red Hat Family:** Known for enterprise reliability and `.rpm` packages (e.g., RHEL, Fedora, Rocky Linux, AlmaLinux).
* **Arch Family:** Rolling-release distros focused on customization and bleeding-edge software (e.g., Arch Linux, Manjaro).

---

## 5. Ubuntu vs. RHEL vs. CentOS

| Feature | Ubuntu | RHEL (Red Hat Enterprise Linux) | CentOS (CentOS Stream) |
| :--- | :--- | :--- | :--- |
| **Maintainer** | Canonical | Red Hat (IBM) | Red Hat / CentOS Community |
| **Primary Use** | Desktops, cloud VMs, developer workstations, servers. | Mission-critical enterprise servers and corporate infrastructure. | Upstream testing ground for RHEL; development/staging servers. |
| **Package Manager** | `apt` (`.deb` packages) | `dnf` / `yum` (`.rpm` packages) | `dnf` / `yum` (`.rpm` packages) |
| **Cost & Support** | Free to use; paid enterprise support via Ubuntu Pro. | Paid subscription required for official support and updates. | Free; community-supported (no official Red Hat SLA). |
| **Release Model** | Fixed releases every 6 months; LTS every 2 years. | Long-term, heavily tested enterprise releases (~10-year lifecycle). | Rolling preview ("midstream") sitting just ahead of RHEL. |

> **Note:** Classic CentOS Linux was discontinued; **Rocky Linux** and **AlmaLinux** now serve as the free, 1:1 binary-compatible replacements for RHEL.

---

## 6. CLI vs. GUI
Linux can be operated through two primary interfaces:

* **CLI (Command-Line Interface):** A text-based terminal where you type commands (e.g., `ls`, `cd`, `grep`).
  * *Pros:* Fast, lightweight, easily automated via Bash scripts, and essential for managing remote servers over SSH.
* **GUI (Graphical User Interface):** Visual windows, icons, and menus (e.g., GNOME, KDE Plasma, XFCE).
  * *Pros:* Intuitive for beginners, ideal for desktop productivity, web browsing, and multimedia.

---

## 7. The Linux Boot Process
When you press the power button, Linux goes through four sequential stages to go from bare hardware to a login screen:

### Step 1: BIOS / UEFI (Firmware Initialization)
* The motherboard firmware runs a **POST (Power-On Self-Test)** to verify hardware health (RAM, CPU, storage).
* Once hardware checks pass, BIOS (legacy MBR) or UEFI (modern GPT) locates the bootable drive and hands control to the bootloader.

### Step 2: GRUB (Grand Unified Bootloader)
* **GRUB2** is the standard Linux bootloader stored in the boot sector or EFI System Partition.
* It presents a boot menu allowing you to select an OS or kernel version, loads the compressed Linux kernel (`vmlinuz`) and temporary root filesystem (`initramfs`) into RAM, and passes control to the kernel.

### Step 3: Kernel Initialization
* The Linux kernel decompresses itself in memory, initializes hardware drivers, mounts the temporary `initramfs` to load necessary storage drivers, and finally mounts the actual root filesystem (`/`) in read-only mode.
* Once ready, the kernel starts the very first user-space process (**PID 1**).

### Step 4: `systemd` (Init System)
* **`systemd`** is the modern init system (PID 1) responsible for bringing up the rest of the operating system.
* It reads unit files to mount remaining filesystems, start networking, launch background daemons (SSH, firewall, logging), and bring the system to its default target (e.g., `multi-user.target` for CLI or `graphical.target` for GUI) where you get a login prompt.
