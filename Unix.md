

| Desc | Command |
| ------ | ------ |
| OS Info | cat /etc/*release <br /> uname|
| CPU Info | lscpu <br/> uname -a <br/> hostnamectl     #RH7<br/> cat /proc/cmdline \| grep isolcpu |
| Services Info | systemctl    #RH7(systemd) <br/> service --status-all    #RH6(SysVInit)|
| Memory Info(RAM/Swap) | free -h <br/> cat /proc/meminfo <br/> cat /proc/meminfo \| grep Swap <br /> cat /proc/meminfo \| grep MemTotal|
| Network Info | hostname -I <br/> ip a <br/> ifconfig <br/> netstat -nap <br/> /sbin/lspci \| grep Solarflare <br/> netstat -io \| grep bond0 |
| Storage Info <br/> Block devices info. SSD/HDD  | df -h <br/> lsblk |
| Processes Info | uptime <br/> top <br/> htop <br/> ps -ef <br/> lsof <br/> lsof \| grep \<PID> <br/> lsof -i :<PROT_NUM>|
| VM or Physical | dmesg \| grep -i Hyper <br/> lscpu \| grep -i Hyper |
| List of Ports Used <br/> | netstat -tunlep \| grep LISTEN \| awk '{print $4}' <br/> netstat -nap | grep <PID> <br/> ss -tunlp <br /> lsof -P -iTCP |
| TimeKeeper(NTP/PTP) | tkstatus |
| World Wide Port Names | systool -c fc_host -v \| grep port_name |
| Command Help/ Manual | apropos \<KEYWORD> <br/> man \<COMMAND> |







