
# Solutions for SadServers Scenarios

## 🕵️ Scenario: Saint John

**Link:** [https://sadservers.com/scenario/saint-john](https://sadservers.com/scenario/saint-john)

### Steps

1. Find the PID of the process using the log file:

   ```bash
   lsof /var/log/bad.log
   ```

2. Kill the process using its PID:

   ```bash
   kill <pid>
   ```

---

## 🕵️ Scenario: Command Line Murders

**Link:** [https://sadservers.com/scenario/command-line-murders](https://sadservers.com/scenario/command-line-murders)

### Steps

1. Write the murderer’s name to the solution file:

   ```bash
   echo "Joe Germuska" > ~/mysolution
   ```

2. Verify using MD5 checksum:

   ```bash
   md5sum ~/mysolution
   ```

   Expected output checksum:

   ```
   9bba101c7369f49ca890ea96aa242dd5
   ```

---

## 🖥️ Scenario: Manhattan

**Link:** [https://sadservers.com/newserver/manhattan](https://sadservers.com/newserver/manhattan)

### Issue

After investigation, we found the cluster is not running because there was no free disk space. Running:

```bash
df -h
```

gave the following results:

```
Filesystem       Size  Used Avail Use% Mounted on
udev             224M     0  224M   0% /dev
tmpfs             47M  1.5M   46M   4% /run
/dev/nvme1n1p1   7.7G  1.2G  6.2G  16% /
tmpfs            233M     0  233M   0% /dev/shm
tmpfs            5.0M     0  5.0M   0% /run/lock
tmpfs            233M     0  233M   0% /sys/fs/cgroup
/dev/nvme1n1p15  124M  278K  124M   1% /boot/efi
/dev/nvme0n1     8.0G  8.0G   28K 100% /opt/pgdata
```

### Steps to Fix

1. Move the backup file to free space:

   ```bash
   sudo mv /opt/pgdata/file2.bk /root/
   ```

2. Start PostgreSQL:

   ```bash
   sudo systemctl start postgresql@14-main
   sudo systemctl status postgresql@14-main
   sudo ss -tulpn | grep 5432
   ```

3. Insert a test record into the database:

   ```bash
   sudo -u postgres psql -c "insert into persons(name) values ('jane smith');" -d dt
   ```

---

## 🌐 Scenario: Jakarta

**Link:** [https://sadservers.com/scenario/jakarta](https://sadservers.com/scenario/jakarta)

### Steps

1. Edit the `/etc/hosts` file:

   ```bash
   sudo nano /etc/hosts
   ```

2. Add the following line:

   ```
   172.217.2.46   google.com
   ```

3. Test that `google.com` resolves to the given IP:

   ```bash
   ping google.com
   ```  

---
