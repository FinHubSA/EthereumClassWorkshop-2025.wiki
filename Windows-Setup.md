# Windows Subsystem for Linux

We will use the Windows Subsystem for Linux (WSL) which lets developers install a Linux distribution (such as Ubuntu, OpenSUSE, Kali, Debian, Arch Linux, etc) and use Linux applications, utilities, and Bash command-line tools directly on Windows, unmodified, without the overhead of a traditional virtual machine or dualboot setup.

Check to see you are running windows 11 or windows 10 version 2004 or higher.
- To check your Windows version, you can go to Settings > System > About.

Please follow the instructions on the official [microsoft website](https://learn.microsoft.com/en-us/windows/wsl/install)

## File System

The WSL (Windows Subsystem for Linux) file system is separate from the Windows file system, meaning that when you access files within a Linux distribution through WSL, you are interacting with a distinct file system isolated from your regular Windows files, even though you can access them both from within your Windows environment; essentially, WSL runs its own Linux file system within Windows.

### Navigate WSL file system

1. Enter "\\wsl$" in the File Explorer address bar to view all of your Linux distributions.

2. Run explorer.exe . from within your Linux distribution to open Windows File Explorer to view that Linux distribution's files.

# Git Bash - Alternative


