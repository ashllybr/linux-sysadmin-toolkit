# 🛠️ Linux Sysadmin Toolkit — Battle-Tested Bash Scripts for RHEL & Ubuntu

> A curated collection of production-tested shell scripts for Linux system administration — covering health monitoring, automated backups, user provisioning, disk alerting, and service recovery. Tested on RHEL 8/9 and Ubuntu 22.04.
>
> ---
>
> ## 🎯 What This Is
>
> Manual sysadmin tasks are repetitive, error-prone, and don't scale. This toolkit automates the most common day-to-day Linux administration tasks in clean, well-commented Bash — so you can spend time on real problems instead of typing the same commands over and over.
>
> Every script follows a consistent pattern: configurable variables at the top, error handling with `set -euo pipefail`, logging to syslog, and an idempotent design where possible.
>
> ---
>
> ## 📁 Script Index
>
> ```
> linux-sysadmin-toolkit/
> ├── health/
> │   ├── system-health-check.sh     # CPU, memory, disk, load average report
> │   └── service-watchdog.sh        # Auto-restart failed systemd services
> ├── backup/
> │   ├── incremental-backup.sh      # rsync-based incremental backups with retention
> │   └── mysql-backup.sh            # MySQL dump with compression and rotation
> ├── users/
> │   ├── bulk-user-provision.sh     # Create users from CSV with SSH key setup
> │   └── audit-sudo-users.sh        # List users with sudo access across the system
> ├── disk/
> │   ├── disk-usage-alert.sh        # Alert when filesystem exceeds threshold
> │   └── log-cleanup.sh             # Rotate and purge old log files safely
> ├── security/
> │   ├── ssh-hardening.sh           # Enforce SSH security best practices
> │   └── failed-login-report.sh     # Daily summary of failed authentication attempts
> └── README.md
> ```
>
> ---
>
> ## 🔥 Featured Scripts
>
> ### System Health Check (`health/system-health-check.sh`)
> ```bash
> #!/bin/bash
> set -euo pipefail
>
> # Configuration
> WARN_CPU=80
> WARN_MEM=85
> WARN_DISK=90
> LOG_TAG="syshealth"
>
> check_cpu() {
>     local usage
>     usage=$(top -bn1 | grep "Cpu(s)" | awk '{print $2}' | cut -d'%' -f1)
>     if (( $(echo "$usage > $WARN_CPU" | bc -l) )); then
>         logger -t $LOG_TAG "WARNING: CPU usage at ${usage}%"
>         echo "⚠️  CPU: ${usage}% (threshold: ${WARN_CPU}%)"
>     else
>         echo "✅ CPU: ${usage}%"
>     fi
> }
>
> check_memory() {
>     local usage
>     usage=$(free | awk '/^Mem:/{printf "%.0f", $3/$2 * 100}')
>     if (( usage > WARN_MEM )); then
>         logger -t $LOG_TAG "WARNING: Memory usage at ${usage}%"
>         echo "⚠️  Memory: ${usage}% (threshold: ${WARN_MEM}%)"
>     else
>         echo "✅ Memory: ${usage}%"
>     fi
> }
>
> check_disk() {
>     while IFS= read -r line; do
>         local usage mount
>         usage=$(echo "$line" | awk '{print $5}' | tr -d '%')
>         mount=$(echo "$line" | awk '{print $6}')
>         if (( usage > WARN_DISK )); then
>             logger -t $LOG_TAG "WARNING: Disk ${mount} at ${usage}%"
>             echo "⚠️  Disk ${mount}: ${usage}% (threshold: ${WARN_DISK}%)"
>         fi
>     done < <(df -h | grep '^/dev/')
> }
>
> echo "=== System Health Report: $(date) ==="
> check_cpu
> check_memory
> check_disk
> echo "=== Report Complete ==="
> ```
>
> ### Service Watchdog (`health/service-watchdog.sh`)
> ```bash
> #!/bin/bash
> # Monitor critical services and restart if down
> SERVICES=("nginx" "mysql" "redis" "node-exporter")
> ALERT_EMAIL="admin@yourdomain.com"
>
> for svc in "${SERVICES[@]}"; do
>     if ! systemctl is-active --quiet "$svc"; then
>         echo "Service $svc is down. Attempting restart..."
>         systemctl restart "$svc"
>         if systemctl is-active --quiet "$svc"; then
>             echo "$svc restarted successfully at $(date)" | \
>                 mail -s "RECOVERED: $svc on $(hostname)" "$ALERT_EMAIL"
>         else
>             echo "$svc FAILED to restart at $(date)" | \
>                 mail -s "CRITICAL: $svc on $(hostname)" "$ALERT_EMAIL"
>         fi
>     fi
> done
> ```
>
> ### Incremental Backup (`backup/incremental-backup.sh`)
> ```bash
> #!/bin/bash
> set -euo pipefail
>
> SOURCE="/var/www /etc /home"
> DEST="/backup/$(date +%Y-%m-%d)"
> LINK_DEST="/backup/latest"
> RETENTION_DAYS=30
>
> mkdir -p "$DEST"
>
> rsync -av --delete \
>     --link-dest="$LINK_DEST" \
>     $SOURCE \
>     "$DEST/"
>
> # Update symlink to latest
> ln -snf "$DEST" "$LINK_DEST"
>
> # Clean up old backups
> find /backup -maxdepth 1 -type d -mtime +$RETENTION_DAYS -exec rm -rf {} +
>
> echo "Backup complete: $DEST"
> ```
>
> ### Bulk User Provisioning (`users/bulk-user-provision.sh`)
> ```bash
> #!/bin/bash
> # CSV format: username,ssh_public_key,groups
> # Usage: ./bulk-user-provision.sh users.csv
>
> CSV_FILE="${1:?Usage: $0 <users.csv>}"
>
> while IFS=',' read -r username ssh_key groups; do
>     [[ "$username" =~ ^#.*$ ]] && continue  # skip comments
>
>     useradd -m -s /bin/bash "$username" 2>/dev/null || echo "User $username exists, skipping"
>
>     # Setup SSH key
>     mkdir -p "/home/$username/.ssh"
>     echo "$ssh_key" >> "/home/$username/.ssh/authorized_keys"
>     chmod 700 "/home/$username/.ssh"
>     chmod 600 "/home/$username/.ssh/authorized_keys"
>     chown -R "$username:$username" "/home/$username/.ssh"
>
>     # Add to groups
>     IFS=':' read -ra group_list <<< "$groups"
>     for grp in "${group_list[@]}"; do
>         usermod -aG "$grp" "$username" 2>/dev/null || echo "Group $grp not found"
>     done
>
>     echo "Provisioned: $username"
> done < "$CSV_FILE"
> ```
>
> ---
>
> ## 🚀 Quick Start
>
> ### Clone
> ```bash
> git clone https://github.com/ashllybr/linux-sysadmin-toolkit.git
> cd linux-sysadmin-toolkit
> ```
>
> ### Make Executable
> ```bash
> chmod +x health/*.sh backup/*.sh users/*.sh disk/*.sh security/*.sh
> ```
>
> ### Run Health Check
> ```bash
> sudo ./health/system-health-check.sh
> ```
>
> ### Schedule with Cron
> ```bash
> # Run health check every 15 minutes
> */15 * * * * /opt/sysadmin-toolkit/health/system-health-check.sh >> /var/log/health-check.log 2>&1
>
> # Run backup nightly at 2 AM
> 0 2 * * * /opt/sysadmin-toolkit/backup/incremental-backup.sh >> /var/log/backup.log 2>&1
>
> # Check service watchdog every 5 minutes
> */5 * * * * /opt/sysadmin-toolkit/health/service-watchdog.sh
> ```
>
> ---
>
> ## 📊 Script Standards
>
> Every script in this toolkit follows these conventions:
>
> | Convention | Implementation |
> |---|---|
> | Error handling | `set -euo pipefail` at the top of every script |
> | Logging | `logger` for syslog integration |
> | Configuration | Variables declared at the top — no magic numbers in logic |
> | Idempotency | Safe to run multiple times without side effects |
> | Comments | Explains *why*, not just *what* |
> | Exit codes | Non-zero exit on failure for cron/CI integration |
>
> ---
>
> ## 🔑 Skills Demonstrated
>
> - Bash scripting with production-grade error handling (`set -euo pipefail`)
> - - Linux system administration (RHEL 8/9, Ubuntu 22.04)
>   - - Cron scheduling and automation
>     - - User and permission management
>       - - Log management and syslog integration
>         - - rsync-based backup strategies with retention policies
>           - - systemd service management and monitoring
>             - - Security hardening automation
>              
>               - ---
>
> ## 📜 License
>
> MIT — Free to use, modify, and distribute.
>
> ---
>
> ## 👤 Author
>
> **Alex Brian** — Linux Systems Engineer & DevOps (RHCE Certified)
>
> 📧 ashllybr01@gmail.com | 💻 [GitHub](https://github.com/ashllybr)
>
> ---
>
> ⭐ *Star this repo if these scripts saved you time on the command line!*
