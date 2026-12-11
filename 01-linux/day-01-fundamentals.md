Day 1: Linux Fundamentals, Environment Setup & Package Management

1. Core Concepts

Operating System & Linux Kernel: The OS bridges user applications and physical hardware. The Linux kernel is the core engine handling process scheduling, memory allocation, disk/filesystem I/O, and network management.

Linux Distributions (Distros): Ubuntu, Debian, Fedora, and Red Hat all share the same core Linux kernel, differing in their bundled utilities, default configurations, and package managers.

Why Linux Dominates Production: Zero licensing costs, open-source community security auditing, stability, and lightweight performance on servers and containers.

2. Lab Environment Setup (Local WSL + GitHub Codespaces)

To avoid ongoing cloud billing costs while learning, this lab uses a local WSL Ubuntu environment synced to GitHub, with GitHub Codespaces as a cloud backup.

Local Git & GitHub CLI Authentication Workflow

# Clone the portfolio repository to local WSL Ubuntu
cd ~
git clone https://github.com/Gloriann-a/devops-zero-to-hero.git
cd devops-zero-to-hero

# Configure Git identity
git config --global user.name "Gloriann-a"
git config --global user.email "your-github-email@users.noreply.github.com"

# Authenticate with GitHub via GitHub CLI (avoids HTTPS 403 token issues)
sudo apt update && sudo apt install gh -y
gh auth login


3. Ubuntu Package Management (apt)

Package managers automate installing, updating, searching, and removing software along with dependencies.

sudo apt update               # Refresh the local index of available packages
apt search <keyword>          # Search repositories for a package (e.g., apt search tree)
sudo apt install <package> -y # Install a package (e.g., python3, tree, gh)


4. Key Takeaways

Always run sudo apt update before sudo apt install on a fresh environment so package metadata is up to date.

When using GitHub Codespaces, Stop the Codespace when finished (instead of deleting) to preserve free monthly compute hours while keeping installed tools intact.
