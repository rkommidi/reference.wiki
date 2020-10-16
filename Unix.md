
### OS Info
```sh
cat /etc/*release
uname
```

### CPU Info 
```sh
lscpu
uname -a
hostnamectl                           #RH7
cat /proc/cmdline | grep isolcpu 

top
sar -P 1     # By CPU
sar -q 5 2   # Runqueue - load average
sar -u 5 2   # utilization
more /proc/cpuinfo
lshw
lscpu

```


### Services Info
```sh
systemctl                             #RH7(systemd) 
service --status-all                  #RH6(SysVInit)
```
### Memory Info(RAM/Swap)
```sh
free -h 
cat /proc/meminfo 
cat /proc/meminfo | grep Swap 
cat /proc/meminfo | grep MemTotal
grep -e VmSize -e VmRSS /proc/PID/status   # Check Memory Leak ( RSS - Resident Set Size )
swapon -s, swapoff -a # Enable/Disable devices and files for paging and swapping
htop
```

### Network Info 
```sh
hostname -I
ip a 
ifconfig
netstat -nap 
/sbin/lspci | grep Solarflare 
netstat -io | grep bond0 
sudo iptables -L -n    # firewall rules
```

### Storage Info 
```sh
df -h
lsblk                                  #Block devices info. SSD/HDD  
```

### Processes Info  
```sh
uptime 
top  
htop  
ps -ef  
lsof 
lsof | grep <PID> 
lsof -i :<PORT_NUM>
```
### Package
```sh
rpm -qa                  # List all packages installed
rpm -qf $(which lscpu)   # List package having binary is associated with
```

### VM or Physical 
```sh
dmesg | grep -i Hyper 
lscpu | grep -i Hyper 
```
### Performance
```sh
time
nice -n     # n ranges from -20 to +19 (-20 most priority). e.g nice --20 <command>
strace -c -o /tmp/s.out ./somescript.sh. 

/proc          # Files contents are generated dynamically by executing kernel functions
ulimit -a      # Resource limits for process
sysctl -a      # To list kernel settings ( /proc/sys )

perf record <command> # performance analysis tool, generates perf.out file
perf report           # displays report based on perf.out file


pmstat          #High-level system performce overview
/usr/share/systemtap/examples # systemtap examples 
```


### List of Ports Used 
```sh
netstat -tunlep | grep LISTEN | awk '{print $4}' 
netstat -nap | grep <PID> 
ss -tunlp 
lsof -P -iTCP 
```

### TimeKeeper(NTP/PTP) 
```sh
tkstatus 
```
### World Wide Port Names 
```sh
systool -c fc_host -v | grep port_name 
```

### Command Help/ Manual 
```sh
apropos <KEYWORD> 
man <COMMAND> 
```







