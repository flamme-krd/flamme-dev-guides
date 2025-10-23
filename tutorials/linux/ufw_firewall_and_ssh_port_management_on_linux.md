# 🛡️ UFW Firewall and SSH Port Management on Linux

This guide explains:

✅ What UFW is and why to use it
✅ Enabling and disabling the firewall
✅ Adding and removing firewall rules
✅ Best practices for securing Linux servers
✅ Changing the SSH port and allowing access for specific IPs

> ⚠️ Note: This tutorial uses **Ubuntu/WSL**, but most steps also apply to other Linux distributions with minor adjustments.

---

## 📋 Prerequisites

* Ubuntu or other Linux distro installed
* `sudo` privileges
* SSH server (`openssh-server`) installed if you want to manage SSH
* Basic understanding of terminal commands

---

## 🔎 Step 1: What is UFW and Why Use It?

UFW (**Uncomplicated Firewall**) is a simple interface to manage Linux firewall rules.

**Benefits:**

* Protects your server from unauthorized access
* Easy to manage ports and protocols
* Restrict access to services like SSH, HTTP, or MySQL
* Provides logging for security monitoring

---

## 🟢 Step 2: Check Firewall Status

```bash
sudo ufw status
sudo ufw status verbose
```

* `inactive` → firewall is off
* `active` → firewall is running with rules applied

---

## 🟢 Step 3: Enable / Disable UFW

Enable the firewall:

```bash
sudo ufw enable
```

Disable the firewall:

```bash
sudo ufw disable
```

> ⚠️ Always allow SSH before enabling UFW to avoid being locked out.

---

## 🟢 Step 4: Default Policies

Set default behavior:

```bash
sudo ufw default deny incoming   # Block all incoming connections by default
sudo ufw default allow outgoing  # Allow all outgoing connections
```

---

## 🟢 Step 5: Adding / Removing Rules

### Allow a Port

```bash
sudo ufw allow 80         # HTTP
sudo ufw allow 443        # HTTPS
sudo ufw allow 22         # SSH
```

### Deny a Port

```bash
sudo ufw deny 23          # Block Telnet
```

### Allow TCP/UDP

```bash
sudo ufw allow 53/udp
sudo ufw allow 25/tcp
```

### Allow a Specific IP to a Specific Port

```bash
sudo ufw allow from 192.x.x.x to any port 45625 proto tcp
```

### Remove a Rule

```bash
sudo ufw delete allow 22/tcp
sudo ufw delete allow from 192.x.x.x to any port 45625 proto tcp
```

---

## 🟢 Step 6: SSH Port Management

### Change SSH Port

1. Edit the SSH server configuration:

```bash
sudo nano /etc/ssh/sshd_config
```

2. Find the line:

```bash
#Port 22
```

3. Uncomment and change it, e.g.:

```bash
Port 45625
```

4. Save and exit (`Ctrl+O`, Enter, `Ctrl+X`)

5. Allow the new port in UFW:

```bash
sudo ufw allow 45625/tcp
```

6. Restart SSH:

```bash
sudo service ssh restart
```

7. Test the new port:

```bash
ssh -p 45625 username@localhost
```

> ⚠️ Keep your old SSH session open until confirmed to avoid lockout.

---

## 🟢 Step 7: Best Practices

* Always allow SSH before enabling the firewall
* Use non-standard SSH ports to reduce automated attacks
* Restrict SSH access by IP whenever possible
* Keep UFW enabled at all times
* Periodically review rules:

```bash
sudo ufw status numbered
```

* Enable logging for auditing (/var/log/ufw.log):

```bash
sudo ufw logging on
```

---

## ✅ Step 8: Useful Commands Reference

| Action             | Command                                                        |
| ------------------ | -------------------------------------------------------------- |
| Enable firewall    | `sudo ufw enable`                                              |
| Disable firewall   | `sudo ufw disable`                                             |
| Allow port         | `sudo ufw allow 80/tcp`                                        |
| Allow port from IP | `sudo ufw allow from 192.x.x.x to any port 45625 proto tcp` |
| Delete rule        | `sudo ufw delete allow 80/tcp`                                 |
| Check status       | `sudo ufw status verbose`                                      |
| Restart SSH        | `sudo service ssh restart`                                     |
| Test SSH           | `ssh -p 45625 user@localhost`                                  |

---

## ✅ Done!

Your Linux server is now **protected with UFW**, and SSH is **secured with a custom port and optional IP restriction**.
You can safely manage incoming connections and restrict access to sensitive services.

---

## ✍️ About the Author

Created by **Muhammed Asaad** – Computer Engineer.

🔗 **GitHub:** [https://github.com/ox0d](https://github.com/ox0d)