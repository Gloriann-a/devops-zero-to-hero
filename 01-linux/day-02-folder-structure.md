Day 2: Linux PATH & Filesystem Hierarchy1. How Linux Finds Commands ($PATH)When you type a command like ls or python3, Linux searches through a colon-separated list of directories stored in the $PATH environment variable until it finds the matching executable binary.echo $PATH        # Print all directories Linux searches for executables
which bash        # Show the exact binary location of bash (e.g., /usr/bin/bash)
which python3     # Show the exact binary location of python3
2. Essential Linux Directory Structure (/)Everything in Linux starts at the root directory (/). Key system directories every DevOps engineer uses daily:DirectoryPurpose & What Lives Inside/Root directory — top of the entire Linux filesystem hierarchy/bin & /usr/binEssential user command binaries (ls, cp, bash, python3)/sbin & /usr/sbinSystem administration binaries (reboot, iptables, fdisk)/etcSystem-wide configuration files (network, SSH, users, services)/varVariable data that grows over time, especially logs in /var/log/procVirtual filesystem exposing live kernel & hardware state (cpuinfo, meminfo, PIDs)/tmpTemporary files created by users and applications (cleared on reboot)/homePersonal directories for regular users (e.g., /home/gloria)/rootHome directory for the root superuser/optOptional third-party software packages3. Commands Practiced in Lab# Verify OS & Kernel
uname -a                         # Display Linux kernel version & system architecture
cat /etc/os-release              # Confirm Ubuntu version details

# Explore Filesystem & Flags
ls /                             # List top-level directories under root
ls -la /                         # Long format (-l) including hidden files (-a)
ls -ltr /var/log                 # Long format (-l), sorted by time (-t), reversed (-r) so newest logs appear at the bottom
ls /etc | head -n 15             # Preview the first 15 items in /etc

# Inspect Virtual Kernel Files & Directory Trees
cat /proc/cpuinfo | head -n 10   # View live virtual CPU info exposed by the kernel
tree -L 1 /                      # Visualize root folder hierarchy 1 level deep
tree -L 2                        # Visualize current project directory 2 levels deep
4. Breaking Down Common ls Flags-l (Long listing): Shows permissions, owner, group, file size, and last modified timestamp.-a (All): Shows hidden files and folders starting with a dot (. and ..).-t (Time): Sorts files by modification time (newest first).-r (Reverse): Reverses the sort order — combining -ltr puts the most recent logs right above your terminal prompt!
