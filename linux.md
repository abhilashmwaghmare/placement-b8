what is linux ?
what  
How 
when 

what is shell ?
types of shells ?
diff between hardlink & softlink ?
inode ? metadata = data of data

# How can we can check the running process in linux ?
top , ps -aux 

# which command we will used for live / real time monitoring ?
top,  htop 

# diff between chown and chmod ?
# how can we check the hidden files in linux ?
ls -a 
ls -la 
# how can you check the size of files and directory ?
du -sh 
# how can you check the storage  of in linux os ?
df -hT 
# how can we memory/swap memory inm linux os ?
free -h 
# what is the uid of root user ?
0 
# diff between root user & system user ? uid 1 -999


# diff  useradd & adduser ?
# Tell me the command to yanked the file ?
 yy - copy -- 5yy 

# how can you expire the local user account ?
chage -E "date n time"

# what is umask ?

root user - 022 
local user -002


# How can you check the kernal version in linux os ?
uname -r 


# Tell me the command to findout which os you are using and version ?

/etc/os-release

# what is diff between nice & renice ?


# troubleshooting ?

# if a process consuming too much cpu , How wil you handle it or how will you identify and resolve the issue?

top pid ps -aux htop 
kill -9 pid 

nice renice -20 +19 

# If your service apache , nginx , ssh is not starting , what do you check ?

/var/log/nginx/error.log
systemctl status nginx 
journalctl 

netstat -tulpn 

# cron job is not working , how wil you debug it ?
crontab -e 
var/log/syslog 
crontab -l 

# you get a "permission denied" error , while accesing a file , how do you resolve ?

ll 
permision rwx ls touch edit wq! ---

chown user:group file 
chmod 777 file 

#  sytem slows high load average but CPU usage is low , why ?

uptime 
iostat - ps -axjf -- tree format 1st process parent process child process 

  ps -aux,  man ps , ps --help

, pid 

# Diff between ps -aux & ps aux ?

# How can you provide a temporary access to the perticular user ? for the specific command ?
/etc/sudoers 

line number 48 
root      ALL(ALL:ALL)  ALL
abhilash  ALL(ALL:ALL)  /usr/sbin/adduser

sudo abhilash 

# what is ifconfig ? netstat ?

# How can you check the IP address of a linux os ?
# How do you check which ports are listening on a server ?
netstat -tulpn 
# what is OSI model ?
# diff between TCP and UDP ?
# Basic ports numbers ?




## AWS 

EC2 
 # what are instance types in aws ec2 ?

 # what are the purchasing options in ec2 ?
 # on demand & spot instance ?

 # what are types of placement group ? use case ?

 # status check of ec2 ? what is 0/2 1/2 2/2 3/3 ?

 #  what is diff sg & NACL ?
 # 


ALB 

# types of LB ?
# diff between ALB & NLB ? 
# what is target group ?


# How can create a highly available and highly scalable application?

ASG

diff betwwen horizantal scaling and vertical scaling ?

types of dynamic scaling ?

autoscaling groups types ?

HOw can you configure or what are the steps you follow to configure the ASG ?


S3

# types of storages classes in s3 ?
# what is s3 versioning ?
# how to host a static website in S3 ?
# what is replication rule in s3 ?


Cloudfront 

cloudwatch

Route 53 
# types of Records ?
# what are the different routing policies in route 53 ?
# diff between simple routing vs  weighted routing vs latency based routing policy ?

IAM 

VPC 

EFS 


# Basic Linux Questions

What is Linux?
 # What: Linux is an open-source, Unix-like operating system kernel. 
 
 # How: It provides the core functionalities like process management, memory management, and file systems. 
 
 # When: Use Linux for its flexibility, scalability, and open-source community support across servers, desktops, and embedded systems.

How do you check the Linux version? What: Linux version reveals the kernel and distribution details. How: Run: bash Copy code uname -r cat /etc/os-release When: Check the version to verify compatibility with applications or troubleshoot environment-specific issues.

When would you use the chmod command? What: chmod modifies file and directory permissions. How: Use syntax like: bash Copy code chmod 755 filename The first digit grants permissions to the owner. The second and third digits apply to the group and others. When: Use it to control access to sensitive files or scripts.

What is the difference between su and sudo? What: Both provide elevated privileges, but in different ways. How: su switches to another user account. sudo runs commands with elevated privileges without switching users. When: Use su for prolonged administrative tasks and sudo for isolated commands.

When would you use grep? What: grep searches for patterns in files or output. How: Example: bash Copy code grep "pattern" filename When: Use it to locate specific content within logs or configuration files.

Intermediate Linux Questions

How do you monitor processes in Linux? What: Monitoring ensures processes are running efficiently. How: Use tools like top, htop, and ps. When: Monitor when the system shows high CPU, memory usage, or unusual behavior.

What is a shell, and how is it used? What: A shell is a command-line interface for interacting with the OS. How: Enter commands or scripts in terminals like bash or zsh. When: Use a shell for automation, administration, or interactive tasks.

When would you use crontab? What: crontab schedules recurring tasks. How: Edit a cron job using: bash Copy code crontab -e Example for daily backups at midnight: bash Copy code 0 0 * * * /path/to/backup.sh When: Use it for automation of repetitive jobs like backups or cleanups.

What is the difference between hard link and soft link? What: Both link files, but they work differently. How: Hard links share the same inode and remain even if the original is deleted. Soft links (symlinks) point to file paths and break if the target is removed. When: Use hard links for data duplication and soft links for flexible referencing.

How do you troubleshoot disk space issues? What: Identify and resolve storage problems. How: Run commands like: bash Copy code df -h # Disk usage du -sh * # Directory/file sizes When: Use when storage becomes full, or filesystems generate "no space" errors.

Advanced Linux Questions

What is SELinux, and how is it managed? What: SELinux is a security module enforcing strict access policies. How: Check its status: bash Copy code sestatus Change modes: bash Copy code setenforce [0|1] When: Use it in secure environments requiring Mandatory Access Control (MAC).

How do you debug system performance? What: Debugging identifies CPU, memory, and I/O bottlenecks. How: Use tools like vmstat, iostat, and sar. When: Debug when the system is slow, unresponsive, or underperforming.

When would you use the iptables command? What: Configure and manage network firewall rules. How: Allow SSH traffic: bash Copy code iptables -A INPUT -p tcp --dport 22 -j ACCEPT When: Use it to secure Linux servers against unauthorized access.

What is the purpose of LVM (Logical Volume Manager)? What: LVM provides flexible disk management. How: Extend a volume: bash Copy code lvextend -L +10G /dev/vgname/lvname When: Use LVM when resizing, snapshots, or dynamic storage management is needed.

How do you debug boot issues in Linux? What: Debugging identifies startup failures. How: Access GRUB for recovery. Check logs: bash Copy code journalctl -xb dmesg | tail When: Use when a server fails to boot or experiences kernel panics.






# devops 




git ?

git clone vs git fork ?

git push vs git pull vs git fetch ?

git rebase vs git merge ?

git revert vs git reset ?

git branching stargies ?

Explain git lifecycle ?

how do you resolve the merge conflitcs ?



docker ?


# what is docker ?

# how you list the running containers in docker ?
# explain the lifecycle of docker container?
# What are the docker namespaces ?
# Diff between containeraization and virtuallazation ?
# How can you create an image from running container ?
# why we use containers not ec2 instances ?
# what is use case of the docker compose ?
# How will you reduce the size of the docker image ?

# Diff between docker sworm and k8s ?
# what is docker volume ?
# what are the docker networks ?


# Difference between Monolithic and MicroServices ?

# scenariobased # 

# containers exists immediatly after start ? how do you troubleshoot ?

# container stuck in restarting ? why ?

# image pull failure ? docker fails to pull the image so how do you fix it ?

# two containers cannot communicate with each others ? what do you check ?
# container keeps getting killed due to memory ? what do you do ?
# container is consuming high cpu . how do you limit it ?
# 

# 








dockerfile?

Diff between cmd vs entrypoint ?

diff add vs copy ?


how will you remove/clean the unused images in docker ?

how will you remove/clean the unused containers in docker ?
 


jenkins ?


terraform ?


k8s ?


# Arch of k8s ?

# what kube proxy ?

# what is kubelet ?
# what is etcd ?
# what is api server ?

# diff between replica set vs replication controller vs deployment ?
# diff between deployment and statefullset ?

# what is configMap ans secrets ?
# what is pv and pvc ?
# what are deployment statergies in k8s ?

# how do you resolve the crash loop back issue ?
# pod is in pending state ? how do you troubleshoot it ?





sonarqube ?



maven ?



datadog ?

