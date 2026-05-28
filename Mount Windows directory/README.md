# 🪟 Mount Windows Shared Directories on Linux 🐧

> 📖 **Introduction:** This guide provides step-by-step instructions on how to access a shared Windows folder directly from your Linux machine. By mounting the network drive, you can seamlessly read, write, and manage files hosted on a Windows PC as if they were local files on your Linux system.

## 🎯 Purpose
* 🤝 **Cross-Platform Collaboration:** Easily share project files between Windows and Linux environments.
* 🗄️ **Centralized Storage:** Use a single Windows machine or server to host large files (like datasets or media) accessible by your Linux machines.
* 💾 **Automated Backups:** Write backup scripts on Linux that save directly to a Windows drive.
* 💻 **Development:** Edit code on Linux that is executed or compiled on a Windows machine (or vice-versa).

## 🛠️ Tools Required
To complete this setup, you will need:
* 🐧 **Linux Machine:** The client machine accessing the files (e.g., Ubuntu, RedHat, AlmaLinux).
* 🪟 **Windows Machine:** The host machine with file sharing enabled.
* 🛜 **Network Connection:** Both machines must be on the same local network (LAN or VPN).
* 📦 **`cifs-utils`:** A Linux package that provides the means to mount SMB/CIFS shares.

---

## 📋 Prerequisites

Before running the commands, ensure you have the following information from your Windows machine:
1. **IP Address:** e.g., `192.168.1.100`
2. **Share Name:** The name of the folder you shared on Windows (e.g., `SharedFiles`)
3. **Credentials:** Your Windows username and password.

### 📦 Install CIFS Utilities
**CIFS** *(Common Internet File System)* is the standard protocol used for accessing files on Windows servers, NAS devices, or Samba servers. The `cifs-utils` package is a set of userspace tools that enables your Linux system to mount and manage these shares. It acts as the vital bridge between the Linux kernel's CIFS file system and user commands.

Choose the installation command based on your Linux distribution:

**🟠 For Ubuntu / Debian / Mint:**
```bash
sudo apt update
sudo apt install cifs-utils -y
```

**🔴 For RedHat / AlmaLinux / Rocky Linux / CentOS:**
```bash
sudo dnf install cifs-utils -y
```

---

## 🚀 Commands & Examples

### 1️⃣ Create a Mount Point
First, create an empty directory on your Linux machine where the Windows files will appear.

**Command:**
```bash
sudo mkdir -p /mnt/<your_folder_name>
```
**Example:**
```bash
sudo mkdir -p /mnt/windows_share
```

### 2️⃣ Temporary Mount (Resets on Reboot)
If you only need to access the files for a short time, you can mount the share temporarily. 

**Command:**
```bash
sudo mount -t cifs -o username=<Windows_Username> //<Windows_IP>/<Share_Name> /mnt/<your_folder_name>
```
**Example:**
```bash
sudo mount -t cifs -o username=johndoe //192.168.1.100/SharedFiles /mnt/windows_share
```

> [!NOTE]  
> 🔑 You will be prompted to enter your Windows password after running this command.

### 3️⃣ Persistent Mount (Auto-Mount on Boot)
To make the share connect automatically every time you start your Linux machine, you must edit the `/etc/fstab` file.

**Step A: Create a credentials file** (to keep your password secure)
.smbcredentials (or .smbcredentials) is a hidden text file used on Linux and Unix-like operating systems to securely store username and password details for authenticating with Server Message Block (SMB) or CIFS network shares (such as Windows file servers or Samba drives).
```bash
nano ~/.smbcredentials
```
Add your details:
You can remove "domain" if not require.
```text
username=johndoe
password=MySecretPassword123
domain=yourdomain
```
Secure the file so only your user can read it:
```bash
chmod 600 ~/.smbcredentials
```

**Step B: Edit the fstab file**
fstab (File System Table) is a core Linux/Unix configuration file located at /etc/fstab. It dictates which storage devices, partitions, and network shares are automatically mounted, where they should appear in the directory tree, and with what rules (such as read/write permissions or auto-mounting)
```bash
sudo nano /etc/fstab
```
Add the following line to the bottom of the file. 

**Command Syntax:**
```text
//<Windows_IP>/<Share_Name> /mnt/<your_folder_name> cifs credentials=/home/<Linux_User>/.smbcredentials,iocharset=utf8,uid=1000,gid=1000 0 0
```
**Example:**
```text
//192.168.1.100/SharedFiles /mnt/windows_share cifs credentials=/home/linuxuser/.smbcredentials,iocharset=utf8,uid=1000,gid=1000 0 0
```

**Step C: Apply and Test**
Test your `fstab` configuration without rebooting:
```bash
sudo mount -a
```
*(If no errors are displayed, your setup is successful!)*

### 4️⃣ Unmounting the Directory
When you are done and want to disconnect the shared folder safely, use the `umount` command.

**Command / Example:**
```bash
sudo umount /mnt/windows_share
```

---

> [!WARNING]  
> 🚨 **Troubleshooting Tip:** If you encounter a `mount error(13): Permission denied`, double-check your `~/.smbcredentials` file for typos. Also, ensure the folder on the Windows machine has sharing permissions explicitly granted for that specific user in both the "Sharing" and "Security" tabs.
