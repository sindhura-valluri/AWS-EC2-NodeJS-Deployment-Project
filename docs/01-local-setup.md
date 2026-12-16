# 1. Objective:
The first step of this project was to set up and run the Node.js application locally on my Windows laptop before deploying it to AWS. This helped me understand the application's structure, configure its environment and verify that it was working correctly.

# 2. Development Environment:

The tools used for the local setup were:

-Windows 11
-Visual Studio Code
-PowerShell Terminal
-Node.js
-npm (Node Package Manager)
-Git

# 3. Clone the GitHub Repository:
Cloned the application source code from Abhishek Veeramalla's GitHub repository.
Command:
```bash
git clone https://github.com/verma-kunal/AWS-Session.git
```
This downloaded the application source code and created a local project directory.

# 4. Configure Environment Variables:
Created a .env file in the project root directory.
Configured the following variables:

```env
DOMAIN="http://localhost:3000"
PORT=3000
STATIC_DIR="./client"
```

These variables configure the application's local domain, server port and static file directory.
Note: Environment variables are stored separately from the application source code to make configuration easier across different environments.

# 5. Install Dependencies:

Executed the following command from the project directory:

```bash
npm install
```

This installed the dependencies specified in `package.json` and created the `node_modules` directory.
![alt text](<ChatGPT Image Dec 16, 2026, 07_33_40 PM.webp>)

## 6. Start the Application:

Started the application using:

```bash
npm run start
```
This executed the start script defined in `package.json`, which launched the Node.js server.

The application was successfully accessible at:

```text
http://localhost:3000
```
![alt text](<ChatGPT Image Dec 16, 2026, 07_35_11 PM.webp>)

## 7. Verify the Application:

- Confirmed that the Node.js server started successfully.
- Accessed the application through localhost:3000.
- Verified that the application loaded successfully in the browser.

## 8. Key Learnings:

-Understood how to clone a remote GitHub repository.
-Explored the structure of a Node.js application.
-Learned the purpose of environment variables.
-Used npm to install application dependencies.
-Started a Node.js server using an npm script.
-Verified application availability through localhost.

## 9. Screenshots: 

-Screenshots documenting the local setup process are available in the Screenshots directory.
