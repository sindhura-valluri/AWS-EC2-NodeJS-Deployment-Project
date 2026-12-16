# 03 - Application Deployment on AWS EC2

## 1. Objective

The objective of this phase was to deploy a Node.js application on an AWS EC2 Ubuntu instance, configure the required environment variables, install application dependencies and make the application accessible through the EC2 public IP address.

## 2. Clone the Application Repository on EC2

Connected to the Ubuntu EC2 instance and cloned the application repository using:

```bash
git clone https://github.com/verma-kunal/AWS-Session.git
```

Navigated into the application directory:

```bash
cd AWS-Session
```

Inspected the project files using:

```bash
ls
ls -a
```
![alt text](<ChatGPT Image Dec 16, 2026, 07_41_26 PM.webp>)

The project contained:

- Dockerfile
- README.md
- LICENSE
- package.json
- server.js
- client/
- .gitignore

## 3. Configured Environment Variables

Created the environment configuration file using:

```bash
vim .env
```

Configured the following variables:

```env
DOMAIN="http://localhost:3000"
PORT=3000
STATIC_DIR="./client"

PUBLISHABLE_KEY="<STRIPE_TEST_PUBLISHABLE_KEY>"
SECRET_KEY="<STRIPE_TEST_SECRET_KEY>"
```

The Stripe API keys were obtained from the Stripe Dashboard in test mode.

The environment variables provide the application with its configuration, including the server port, static file directory and Stripe integration credentials.

**Security note:** Actual API credentials are intentionally excluded from this documentation. The `.env` file must not be committed to GitHub.
![alt text](<ChatGPT Image Dec 16, 2026, 07_42_50 PM.webp>)

## 4. Install Application Dependencies

Installed the dependencies defined in package.json using:

```bash
npm install
```

The installation completed successfully.

Terminal output indicated:

- 102 packages added.
- 103 packages audited.
- Three high-severity vulnerabilities reported.
![alt text](<ChatGPT Image Dec 16, 2026, 07_44_15 PM.webp>)

## 5. Investigate npm Security Vulnerabilities

Attempted to address the reported vulnerabilities using:

```bash
npm audit fix
```

The audit report continued to identify three high-severity vulnerabilities involving the `semver` package and its dependent packages.

This highlighted the importance of reviewing dependency security reports rather than assuming that an installation is completely secure.
![alt text](<ChatGPT Image Dec 16, 2026, 07_44_30 PM.webp>)

## 6. Start the Node.js Application

Started the application using:

```bash
npm run start
```

The command executed the start script defined in package.json.

The terminal displayed:

```text
Server listening on port: 3000
You may access your app at: http://localhost:3000
```

The Node.js application was successfully started on port 3000.

## 7. Troubleshooting: EADDRINUSE Error

While attempting to start the application again, encountered the following error:

```text
Error: listen EADDRINUSE: address already in use :::3000
```

**Root cause:**

Port 3000 was already occupied by an existing Node.js process. The application was already running, and another instance could not bind to the same port.

**Step 1: Identify the process occupying port 3000**

Executed:

```bash
sudo lsof -i :3000
```

The command identified the Node.js process with PID 9142.

**Step 2: Terminate the existing process**

Executed:

```bash
sudo kill 9142
```

**Step 3: Verify that the port was free**

Executed:

```bash
sudo lsof -i :3000
```

No process was returned, confirming that port 3000 was no longer occupied.

**Step 4: Restart the application**

Executed:

```bash
npm run start
```

The application started successfully.

This troubleshooting exercise helped me understand Linux process identification, port conflicts and process termination.
![alt text](<ChatGPT Image Dec 16, 2026, 07_45_30 PM.webp>)
![alt text](<ChatGPT Image Dec 16, 2026, 07_47_16 PM.webp>)

## 8. Configure AWS Security Group Inbound Rules

To make the application accessible externally, modified the inbound rules of the EC2 instance's associated Security Group.

Added the following rule:

- Type: Custom TCP
- Port Range: 3000
- Purpose: Allow incoming traffic to the Node.js application.

This allowed external traffic to reach the application through port 3000, subject to the configured source restrictions.

## 9. Verify Application Deployment

Opened a web browser on my local Windows machine and accessed the application using:

```text
http://<EC2-PUBLIC-IP>:3000
```

The KubeSimplify Workshops application loaded successfully.

This confirmed that:

- The EC2 instance was reachable.
- The Node.js server was running.
- The application was listening on port 3000.
- The Security Group inbound rule permitted the required traffic.
- The application was accessible through the EC2 public IP address.
![alt text](<ChatGPT Image Dec 16, 2026, 07_48_05 PM.webp>)

## 10. Key Learnings

- Learned how to clone a GitHub repository onto a remote Ubuntu instance.
- Understood how environment variables configure an application.
- Learned how to install and manage Node.js application dependencies using npm.
- Explored npm audit reports and dependency vulnerabilities.
- Understood how to identify processes occupying a particular port using lsof.
- Learned how to terminate processes using kill.
- Understood the relationship between application ports and AWS Security Group inbound rules.
- Successfully deployed and accessed a Node.js application on AWS EC2.

## 11. Screenshots

Screenshots documenting the application deployment, terminal commands, troubleshooting process and successful browser access are available in the Screenshots directory.