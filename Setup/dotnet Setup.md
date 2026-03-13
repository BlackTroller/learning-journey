Step-by-step guide to configure .Net on Arch Linux .

## Step 1 - Update the System

Before installing .NET, it is essential to ensure that the system and base libraries (such as `icu` and `openssl`) are up to date to avoid version conflicts, which are common in rolling release distributions like Arch.

```bash 
#update all system 
sudo pacman -Syu
```

## Step 2 - Install .NET SDK and Runtimes

Arch Linux provides .NET in the official `extra` repositories. The SDK is the complete package you need for compiling and developing applications.

```bash
# Install the SDK (includes the console runtime and build tools)
sudo pacman -S dotnet-sdk

# Install the ASP.NET Core runtime (required for web apps or shared dependencies)
sudo pacman -S aspnet-runtime
```

## Step 3 - Configure Environment Variables

For the system to recognize the .NET installation path and its global tools, you must configure your 
shell file (`~/.zshrc` in my case).
```bash
# Add variables to your shell configuration file (ZSH)
echo 'export DOTNET_ROOT=/usr/share/dotnet' >> ~/.zshrc
echo 'export PATH=$PATH:$DOTNET_ROOT:$DOTNET_ROOT/tools' >> ~/.zshrc

# Reload the configuration for the current terminal session
source ~/.zshrc
```

## Step 4 - Verify the Installation

After configuration, validate that the environment is operational and that the installed versions are as expected.

```bash
# List all active runtimes (execution engines)
dotnet --list-runtimes

# List installed SDKs (development toolsets)
dotnet --list-sdks
```

for more information on how to use .NET CLI you can check more on [[Net Cheat Sheet]].
