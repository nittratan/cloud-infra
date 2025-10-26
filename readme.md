
# Linux Roadmap (for Cloud & Infra)

Goal: Cloud/Infra/DevOps-level Linux mastery — AWS, GCP, Docker, Kubernetes, Jenkins, CI/CD-ready

### 1 - Linux Fundamentals + System Navigation
Goal: System structure, file system navigation, basic commands, and shell usage.
~~~
Concepts:
Linux architecture: Kernel, Shell, User Space
Directory hierarchy (/bin, /etc, /var, /usr, /tmp, /home)
File permissions (rwx, user/group/others)
Absolute vs relative path
User roles: root, sudo, normal users
~~~
~~~
Commands:
pwd, cd, ls, mkdir, rmdir, touch, cp, mv, rm
cat, less, head, tail, grep, find, locate
chmod, chown, chgrp, whoami, id

🧩 Task:
Create a new user devops_user
Give sudo access to it
Change permissions of a file so only owner can read/write it
Find all .log files modified in the last 24 hours

⚙️ Practice:
sudo adduser devops_user
sudo usermod -aG sudo devops_user
find /var/log -type f -mtime -1

~~~
