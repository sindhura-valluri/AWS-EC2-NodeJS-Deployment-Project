# 02 - AWS EC2 Instance Setup and Ubuntu Configuration

## 1. Objective

The objective of this phase was to provision an AWS EC2 virtual machine, establish a secure SSH connection from my local Windows machine and prepare the Ubuntu environment for deploying a Node.js application.

## 2. AWS EC2 Instance Creation

Created an EC2 instance through the AWS Management Console with the following configuration:

- Operating System: Ubuntu
- Instance Type: t2.micro
- Region: Asia Pacific (Hyderabad)
- Authentication: SSH key pair
- Key Pair Format: `.pem`

A new key pair was created and downloaded to my local machine. This key pair was used to authenticate my SSH connection to the EC2 instance.

## 3. Connecting to EC2 Using SSH

Used PowerShell on my Windows laptop to establish an SSH connection to the remote Ubuntu instance.

Command:

```bash
ssh -i "demo-keypair.pem" ubuntu@<EC2-PUBLIC-DNS>
```
The SSH connection was successful.

The Ubuntu welcome screen confirmed that I had connected to the remote EC2 instance.
![alt text](<ChatGPT Image Dec 16, 2026, 07_37_35 PM.webp>)

## 4. Understanding the Remote Environment

After connecting, I inspected the remote machine's system information.

Environment details:

- Operating System: Ubuntu 26.04.1 LTS
- Default User: ubuntu
- Architecture: x86_64
- Private IPv4 Address: 172.31.41.235

This confirmed that I was working inside the remote Linux environment rather than my local Windows machine.

## 5. Updating Ubuntu Package Information

Before installing the required software, I refreshed the package information using:

```bash
sudo apt update
```

This command contacted the configured Ubuntu package repositories and downloaded the latest package metadata.

The terminal reported:

```text
All packages are up to date.
```

This ensured that Ubuntu had the latest available package information before installing additional software.
![alt text](<ChatGPT Image Dec 16, 2026, 07_38_21 PM.png>)

## 6. Installing Node.js

Installed Node.js using Ubuntu's APT package manager.

Command:

```bash
sudo apt install nodejs
```

After installation, verified the Node.js version:

```bash
node -v
```

Output:

```text
v22.22.1
```

Node.js was successfully installed on the EC2 instance.
![alt text](<ChatGPT Image Dec 16, 2026, 07_39_19 PM.webp>)

## 7. Installing npm (Node Package Manager)

Initially, when I checked the npm version using:

```bash
npm -v
```

The terminal returned:

```text
Command 'npm' not found
```

This indicated that npm was not available on the instance.

Installed npm separately using:

```bash
sudo apt install npm
```

Verified the installation:

```bash
npm --version
```

Output:

```text
9.2.0
```

npm was successfully installed and ready to manage the Node.js application's dependencies.
![alt text](<ChatGPT Image Dec 16, 2026, 07_40_04 PM-1.png>)
![alt text](<ChatGPT Image Dec 16, 2026, 07_40_17 PM.webp>)

## 8. Outcome

Successfully provisioned and accessed an Ubuntu EC2 instance through SSH.

Completed the initial Ubuntu environment configuration and installed Node.js and npm.

The EC2 instance was now prepared for the next phase: cloning the application repository, configuring application environment variables and deploying the Node.js application.

## 9. Screenshots

Screenshots documenting the EC2 creation, SSH connection, Ubuntu package update and Node.js/npm installation are available in the Screenshots directory.