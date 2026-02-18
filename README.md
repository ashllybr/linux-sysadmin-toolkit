# linux_sysadmin_toolkit

Bash scripts for Linux server administration. Covers the tasks that come up all the time: health checks, backups, user provisioning, disk monitoring, and service recovery. Tested on RHEL 8/9 and Ubuntu 22.04.

---

## Scripts

```
linux-sysadmin-toolkit/
|- health/
|  |- system-health-check.sh     # CPU, memory, disk report with threshold alerts
|  |- service-watchdog.sh        # Restart failed systemd services and notify
|- backup/
|  |- incremental-backup.sh      # rsync incremental backups with retention
|  |- mysql-backup.sh            # MySQL dump, compressed, with rotation
|- users/
|  |- bulk-user-provision.sh     # Create users from CSV, set up SSH keys
|  |- audit-sudo-users.sh        # List every user with sudo
|- disk/
|  |- disk-usage-alert.sh        # Alert when a filesystem hits a threshold
|  |- log-cleanup.sh             # Rotate and purge old logs
|- security/
|  |- ssh-hardening.sh           # Tighten SSH config
|  |- failed-login-report.sh     # Daily summary of failed auth attempts
|- README.md
```

---

## system-health-check.sh

Checks CPU, memory, and disk against configurable thresholds. Logs warnings to syslog.

```bash
#!/bin/bash
set -euo pipefail

WARN_CPU=80
WARN_MEM=85
WARN_DISK=90
LOG_TAG="syshealth"

check_cpu() {
    local usage
    usage=$(top -bn1 | grep "Cpu(s)" | awk '{print $2}' | cut -d'%' -f1)
    if (( $(echo "$usage > $WARN_CPU" | bc -l) )); then
        logger -t $LOG_TAG "WARNING: CPU at ${usage}%"
        echo "WARNING: CPU ${usage}% (limit ${WARN_CPU}%)"
    else
        echo "OK: CPU ${usage}%"
    fi
}

check_memory() {
    local usage
    usage=$(free | awk '/^Mem:/{printf "%.0f", $3/$2 * 100}')
    if (( usage > WARN_MEM )); then
        logger -t $LOG_TAG "WARNING: Memory at ${usage}%"
        echo "WARNING: Memory ${usage}% (limit ${WARN_MEM}%)"
    else
        echo "OK: Memory ${usage}%"
    fi
}

echo "Health check: $(date)"
check_cpu
check_memory
```

---

## service-watchdog.sh

Checks a list of services and restarts anything that has stopped. Sends an email on recovery or failure.

```bash
#!/bin/bash
SERVICES=("nginx" "mysql" "redis")
ALERT_EMAIL="admin@yourdomain.com"

for svc in "${SERVICES[@]}"; do
    if ! systemctl is-active --quiet "$svc"; then
        systemctl restart "$svc"
        if systemctl is-active --quiet "$svc"; then
            echo "$svc restarted" | mail -s "RECOVERED: $svc on $(hostname)" "$ALERT_EMAIL"
        else
            echo "$svc failed" | mail -s "CRITICAL: $svc on $(hostname)" "$ALERT_EMAIL"
        fi
    fi
done
```

---

## incremental-backup.sh

rsync with --link-dest so unchanged files are hardlinked instead of copied. Keeps disk usage low while giving you full snapshots per day.

```bash
#!/bin/bash
set -euo pipefail

SOURCE="/var/www /etc /home"
DEST="/backup/$(date +%Y-%m-%d)"
LINK_DEST="/backup/latest"
RETENTION_DAYS=30

mkdir -p "$DEST"
rsync -av --delete --link-dest="$LINK_DEST" $SOURCE "$DEST/"
ln -snf "$DEST" "$LINK_DEST"
find /backup -maxdepth 1 -type d -mtime +$RETENTION_DAYS -exec rm -rf {} +
echo "Backup done: $DEST"
```

---

## Running it

```bash
git clone https://github.com/ashllybr/linux-sysadmin-toolkit.git
cd linux-sysadmin-toolkit
chmod +x health/*.sh backup/*.sh users/*.sh disk/*.sh security/*.sh

sudo ./health/system-health-check.sh
```

Cron examples:

```bash
# Health check every 15 minutes
*/15 * * * * /opt/sysadmin-toolkit/health/system-health-check.sh >> /var/log/health-check.log 2>&1

# Backup at 2 AM
0 2 * * * /opt/sysadmin-toolkit/backup/incremental-backup.sh >> /var/log/backup.log 2>&1

# Watchdog every 5 minutes
*/5 * * * * /opt/sysadmin-toolkit/health/service-watchdog.sh
```

---

## Script conventions

- `set -euo pipefail` so scripts stop on any error
- Variables at the top with sensible defaults
- `logger` for syslog integration
- Idempotent where possible
- Non-zero exit codes for cron/CI error detection

---

## Skills this covers

Bash scripting with production error handling, Linux sysadmin on RHEL and Ubuntu, cron scheduling, user management, rsync backups, systemd service monitoring

---

## License

MIT

---

## Author

Alex Brian - Linux systems engineer (RHCE) and DevOps

ashllybr01@gmail.com | github.com/ashllybr
