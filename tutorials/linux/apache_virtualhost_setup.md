````markdown
# 🐧 Apache VirtualHost Setup

This guide explains:

✅ Configuring an Apache VirtualHost for a PHP project  
✅ Setting up `/etc/hosts` for local domains in WSL and Windows  
✅ Fixing permissions and `.htaccess` issues  
✅ Accessing the site from your Windows host  
✅ Optional tips for multiple local projects and automatic host updates

> ⚠️ Note: In this tutorial, the host machine is **Windows 11**, but you can use **any preferred OS** (Linux, macOS, Windows 10) with similar steps for editing your hosts file and accessing the site.

> ⚠️ Note: This tutorial uses **Apache**, but you can use **Nginx** or **Caddy** if you prefer.

---

## 📋 Prerequisites

* WSL2 with a Linux distro (e.g., Ubuntu) installed  
* Apache installed and running inside WSL  
* PHP already installed in WSL (for your project)  
* A PHP project in `/var/www/`  
* `sudo` privileges inside WSL

---

## 🟢 Step 1: Create a VirtualHost for Your PHP Project

Create a new Apache VirtualHost configuration for your project:

```bash
sudo nano /etc/apache2/sites-available/php-fundamentals.conf
````

Add the following:

```apache
# ===============================================================
# VirtualHost for PHP Fundamentals project
# ===============================================================

<VirtualHost *:80>

    # Admin email
    ServerAdmin your.email@example.com

    # Main domain and alias (kebab-case)
    ServerName php-fundamentals.local
    ServerAlias www.php-fundamentals.local

    # Project directory
    DocumentRoot /var/www/php-fundamentals

    # Directory permissions
    <Directory /var/www/php-fundamentals>
        AllowOverride All          # Enable .htaccess
        Require all granted        # Allow access
        DirectoryIndex index.php index.html
    </Directory>

    # Log files
    ErrorLog ${APACHE_LOG_DIR}/php-fundamentals_error.log
    CustomLog ${APACHE_LOG_DIR}/php-fundamentals_access.log combined

</VirtualHost>
```

Enable the site and reload Apache:

```bash
sudo a2ensite php-fundamentals.conf
sudo systemctl reload apache2
```

---

## 🟢 Step 2: Configure `/etc/hosts` in WSL

Edit your WSL hosts file:

```bash
sudo nano /etc/hosts
```

Add your local domain mapping using kebab-case:

```text
# Local development domains
127.0.0.1 php-fundamentals.local
127.0.0.1 www.php-fundamentals.local
```

✅ This allows WSL to resolve the domain locally.

---

## 🟢 Step 3: Fix Permissions and `.htaccess` Issues

Apache may throw a `403 Forbidden` if it cannot read files. Fix this by:

```bash
# Set ownership so Apache can read the files
sudo chown -R root:www-data /var/www/php-fundamentals

# Set directory permissions
sudo chmod -R 775 /var/www/php-fundamentals
```

* `www-data` is Apache’s default user on Ubuntu.
* `775` allows Apache to read and traverse directories.

---

## 🟢 Step 4: Access the Site from Windows Host

By default, `php-fundamentals.local` only works inside WSL. To access it from your Windows machine:

1. Find WSL’s IP address:

```bash
ip addr show eth0 | grep "inet "
```

Example output:

```
inet 172.x.x.x/20 brd 172.y.y.y scope global eth0
```

* Here, `172.x.x.x` is your WSL IP.

2. Edit **Windows hosts file** as Administrator:

```
C:\Windows\System32\drivers\etc\hosts
```

Add:

```
172.29.160.210 php-fundamentals.local
172.29.160.210 www.php-fundamentals.local
```

3. Open your browser in Windows and visit:

```
http://php-fundamentals.local
```

✅ Your WSL-hosted PHP site should now be visible.

---

## 🟢 Step 5: Optional — Multiple Local Projects

You can host multiple projects in WSL. Repeat Steps 1–4 for each:

1. Create a separate VirtualHost, using kebab-case:

```apache
ServerName laravel-project.local
DocumentRoot /var/www/laravel-project
```

2. Add it to `/etc/hosts` in WSL and Windows:

```
127.0.0.1 laravel-project.local
172.29.160.210 laravel-project.local
```

Apache differentiates sites using `ServerName` and `ServerAlias`.

---

## 🟢 Step 6: Optional — Automatically Update Windows Hosts

Since WSL’s IP can change on restart:

1. Create a script in WSL (`/usr/local/bin/update_hosts.sh`):

```bash
#!/bin/bash
IP=$(hostname -I | awk '{print $1}')
WIN_HOSTS="/mnt/c/Windows/System32/drivers/etc/hosts"
grep -v "php-fundamentals.local" "$WIN_HOSTS" > /tmp/hosts.tmp
echo "$IP php-fundamentals.local" >> /tmp/hosts.tmp
sudo cp /tmp/hosts.tmp "$WIN_HOSTS"
echo "Updated Windows hosts with $IP"
```

2. Run it after each WSL start, or add it to `.bashrc` for automatic updates.

---

## ✅ Common Commands Reference

* **Enable site**: `sudo a2ensite site.conf && sudo systemctl reload apache2`
* **Disable site**: `sudo a2dissite site.conf && sudo systemctl reload apache2`
* **Check Apache status**: `sudo systemctl status apache2`
* **Check WSL IP**: `ip addr show eth0 | grep "inet "`
* **Fix permissions**: `sudo chown -R root:www-data /var/www/php-fundamentals && sudo chmod -R 775 /var/www/php-fundamentals`
* **Test from WSL**: `curl http://php-fundamentals.local`
* **Test from Windows**: Open browser → `http://php-fundamentals.local`

---

## ✅ Done!

Your PHP project is now fully accessible from both **WSL** and your **Windows host** using **kebab-case domains**.
Multiple local projects can coexist safely with proper VirtualHost configuration and hosts file mappings.

---

## ✍️ About the Author

Created by **Muhammed Asaad** – Computer Engineer.

🔗 **GitHub:** [https://github.com/ox0d](https://github.com/ox0d)

```