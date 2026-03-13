# 📝 .NET Cheat Sheet
This quick guide contains essential day-to-day commands, explained step-by-step.

## 1. Project Management

Commands to create, compile, and execute your code.

``` bash
# Create a new Console Application
dotnet new console -n MyAwesomeApp

# Create an ASP.NET Core Web API
dotnet new webapi -n MyApiProject

# Restore NuGet packages (usually automatic during build)
dotnet restore

# Build the project (checks for syntax and reference errors)
dotnet build

# Compile and run the application immediately
dotnet run
```

## 2. Package Management (NuGet)

How to manage external libraries in your project.

```bash
# Add a library (e.g., Newtonsoft.Json)
dotnet add package Newtonsoft.Json

# List all packages installed in the current project
dotnet list package

# Remove a package you no longer need
dotnet remove package Newtonsoft.Json
```

## 3. Publishing and Cleaning

Preparing the app for production or clearing the workspace.

```bash
# Clean 'bin' and 'obj' folders (fixes weird cache issues)
dotnet clean

# Publish the app for production (generates optimized binaries)
dotnet publish -c Release -r linux-x64 --self-contained false
```

## 4. Tools and Diagnostics

Useful commands for debugging and maintenance.

```bash
# Install a global tool (e.g., EF Core Tools for databases)
dotnet tool install --global dotnet-ef

# Check detailed environment info (great for troubleshooting)
dotnet --info

# Get help for any specific command
dotnet build --help
```

