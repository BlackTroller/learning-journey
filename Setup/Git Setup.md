Step-by-step guide to configure Git and SSH authentication on Arch Linux to avoid using HTTPS tokens.
## Step 1 - Update the System
Before installing Git, it is essential to ensure that the system and security libraries (such as `openssl` and `glibc`) are up to date.

```bash 
# Update all system 
sudo pacman -Syu
```

## Step 2 - Install Git

Git is available in the official `extra` repositories. On Arch, the installation is straightforward and includes all base tools.

``` bash
# Install the git package
sudo pacman -S git
```

## Step 3 - Identity Configuration

Define your `username` and `email` globally so your commits are correctly identified on GitHub.

```bash
# Set your username
git config --global user.name "Your username"

# Set your email (must match your GitHub email)
git config --global user.email "your-email@example.com"
```

## Step 4 - Generate SSH Key

Generate an Ed25519 key, which is the current standard for security and performance.

```bash
# Generate the key (Press Enter for all default options)
ssh-keygen -t ed25519 -C "your-email@example.com"
```

just press yes to everything.

## Step 5 - Add SSH Key to GitHub

Copy your public key and add it to your GitHub profile setting.
```bash
# View the public key to copy it
cat ~/.ssh/id_ed25519.pub
```

1. Go to GitHub SSH Settings.
2. Click **New SSH key**, give it a title, and paste the content above.
## Step 6 - Connect Repository

Navigate to your vault folder and connect it to GitHub using the SSH protocol.

```bash
# Initialize and push
git init
git add .
git commit -m "feat: initial clean structure"
git branch -M main
git remote add origin git@github.com:BlackTroller/learning-journey.git
git push -u origin main
```

for more information on the commands you can check in [[Git Cheat Sheet]].