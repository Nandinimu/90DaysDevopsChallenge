# Day 05 – Linux Troubleshooting Drill: CPU, Memory, and Logs

## Below I have tried mentioned commands

- Environment basics (2): uname -a, lsb_release -a (or cat /etc/os-release)
- Filesystem sanity (2): create a throwaway folder and file, e.g., mkdir /tmp/runbook-demo, cp /etc/hosts /tmp/runbook-demo/hosts-copy && ls -l /tmp/runbook-demo
- CPU / Memory (2): top/htop/ps -o pid,pcpu,pmem,comm -p <pid>, free -h, vm_stat (mac)
- Disk / IO (2): df -h, du -sh /var/log, iostat/vmstat/dstat
- Network (2): ss -tulpn/netstat -tulpn, curl -I <service-endpoint>/ping
- Logs (2): journalctl -u <service> -n 50, tail -n 50 /var/log/<file>.log

<img width="1697" height="1067" alt="image" src="https://github.com/user-attachments/assets/4ebe556e-f84c-40df-ad64-120ce9822822" />

<img width="1686" height="1052" alt="image" src="https://github.com/user-attachments/assets/f292bd13-f9aa-4c28-8a66-bedae9116d79" />

<img width="1889" height="1068" alt="image" src="https://github.com/user-attachments/assets/b490df2d-a66e-4563-9842-f8be78469ec5" />

<img width="1908" height="1068" alt="image" src="https://github.com/user-attachments/assets/91a132bd-73f3-4a32-b2cb-ee4ccbd4ffad" />
