# Let’s start learning Linux together
The creator will start with common, basic commands as an introduction. The scripts directory will store sample scripts created for various projects and daily work. Contributions are welcome—feel free to help improve the repo and share your knowledge.

## About the LINUX
Linux is an open-source, Unix-like operating system kernel originally created by Linus Torvalds in 1991. Widely used across the IT industry today, it is an essential skill that empowers you to grow and stay competitive in your career.

## Linux Distributions
Linux distributions ("distros") on the market today fall into a few main categories depending on where they are used—like:
- Enterprise Servers: RHEL, Rocky Linux, AlmaLinux
- Cloud & Containers: Ubuntu LTS, Debian, Alpine Linux
- Desktops: Linux Mint, Fedora, Arch Linux
- Specialized Workloads: Kali Linux (cybersecurity), SteamOS (gaming)

## For Window user
Windows users can use the lightweight Linux environment (WSL) to seamlessly run Linux applications and development tools directly on Windows. Below, you’ll find everything you need to install, configure, and start using WSL.

### How to install WSL?
By default, Windows does not enable these features. You only need to do this once:
- Turn on Virtual Machine Platform
- Turn on Windows Subsystem for Linux (WSL)

1. Open Windows PowerShell as an administrator and run the following command to enable the Virtual Machine Platform:
```
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```
2. Run the following command to enable the Windows Subsystem for Linux feature:
```
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
```
3. Once both features are enabled successfully, reboot your computer:
```
Restart-Computer
```
4. After Windows reboots, open Windows PowerShell as an administrator again and run to install Ubuntu:
```
# Install Ubuntu on wsl
wsl --install -d Ubuntu
```
5. Execute this command to ensure wsl installed and running in version2
```
wsl -l -v
# Output should be running:
# NAME        STATE           VERSION
# * Ubuntu    Running
```
# Learn & Understand Linux Directory
Understanding the Linux directory structure is essential for efficient system management, troubleshooting, configuration, and security.

### Key Benefits
- Faster Troubleshooting
- Easy Configuration
- Storage Management
- Better Security
- Cross-Platform Knowledge
- Efficient Automation

### Core Directory Explanation
| Directory | Purpose |
| --- | --- |
| / | Root directory, the top-level starting point of the entire filesystem. |
| /home | User personal directory |
| /root | The administrator's (root user's) home directory. Restricted to root access by default to protect sensitive administrative files |
| /etc | System configuration. Holds editable, system-wide text configuration files |
| /var | A directory for files whose contents change or grow while the system is running—mainly logs, persistent app and database state, caches, spools, temporary files, and (by convention on some distros) web content |
| /bin | A directory that contains everyday executable commands (binaries and scripts) |
| /sbin | A directory that contains admin/maintenance commands |
| /usr | User programs & read-only data. Houses the bulk of installed software, libraries, and documentation |
| /lib | A directory that serves as the shared parts bin for Linux programs. Think of a command in /bin as a coffee maker—it still needs power cords, filters, and spare gaskets from /lib to actually work |
| /opt | Optional third-party software. Self-contained add-on applications not managed by the OS package manager |
| /mnt & /media | Mount points. Directories where secondary drives and external storage are attached |
| /boot | Mount points. Directories where secondary drives and external storage are attached | Bootloader & kernel. Static files required to start the operating system |
| /dev | A directory that stores plug-in files that let programs send data to and from your hardware. They act as helper interfaces (or bridges) between programs and hardware |
| /proc | A virtual directory that stores live system status and running process files |
| /sys | A virtual directory that acts as an organized hardware inventory, showing device details, drivers, and live settings |
| /tmp & /run | Temporary & runtime files. Volatile storage cleared automatically on reboot |
| /srv | A directory that stores data files served by your system to outside users (like websites, shared network folders, or Git repositories) |
| | |

## Sharing Topics
* [Basic Commands](basic_commands.md)
* [File system Permission](file_system_permission.md)
* [Users & Permission](user_permission.md)
* [Bash Shell Scripting and Functions](bash_scripting.md)
* [Sample Scripts - coming soon]()