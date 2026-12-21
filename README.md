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

1. Run Window PowerShell with administrator mode, to enable Virtual Machine Platform
```
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```
2. Enable Windows Subsystem for Linux Feature
```
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
```