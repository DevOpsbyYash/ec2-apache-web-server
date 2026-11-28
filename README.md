# AWS EC2 Apache Web Server Deployment

## Project Overview

This project demonstrates how to install, configure, and deploy a static website using Apache Web Server on an AWS EC2 instance running Ubuntu Linux.

In this project, I used Bash scripts to automate Apache installation and website deployment. I also configured AWS Security Groups to allow secure SSH access and public HTTP access.

The main objective of this project is to understand AWS EC2, Linux server administration, Apache Web Server, and Bash scripting.

## Technologies Used

- **Cloud Platform:** Amazon Web Services (AWS)
- **Compute Service:** Amazon EC2
- **Operating System:** Ubuntu Server 
- **Web Server:** Apache2
- **Scripting Language:** Bash
- **Frontend:** HTML and CSS
- **Security:** AWS Security Groups

## AWS Configuration

| Configuration | Details |
|---|---|
| AWS Region | Asia Pacific (Mumbai) |
| Region Code | us-east-1c |
| Instance Name | Apache-Web-Server |
| Operating System | Ubuntu Server |
| Instance Type | t3.micro |
| Web Server | Apache2 |

### Security Group Configuration

The following inbound rules were configured:

| Type | Port | Source | Purpose |
|---|---:|---|---|
| SSH | 22 | My IP | Secure remote server access |
| HTTP | 80 | 0.0.0.0/0 | Public website access |

**Security Note:** SSH access is restricted to my IP address, while HTTP is publicly accessible so visitors can access the website.

## Architecture

```text
                 Internet
                    |
                    |
             AWS EC2 Instance
                    |
                Ubuntu Linux
                    |
                 Apache2
                    |
              /var/www/html/
                    |
              Custom Website
                 HTML + CSS
                    |
                 Browser
```

## Project Structure

```text
ec2-apache-web-server/
│
├── README.md
│
├── scripts/
│   ├── install_apache.sh
│   └── deploy_website.sh
│
├── website/
│   ├── index.html
│   └── style.css
│
└── screenshots/
    ├── ec2instance.png
    ├── connection.png
    ├── installapache.png
    ├── apachestatus.png
    ├── defaultapachepage.png
    ├── deploywebsite.png
    └── customwebsite.png
```

## Implementation Steps

### Step 1: Launch an EC2 Instance

1. Open the AWS Management Console.
2. Navigate to Amazon EC2.
3. Select Ubuntu Server 24.04 LTS.
4. Configure the instance type and storage.
5. Configure the Security Group.
6. Enable a public IP address.
7. Launch the EC2 instance.

**Screenshot: EC2 Instance**

![EC2 Instance](screenshots/01.ec2-instance.png)

### Step 2: Connect to the EC2 Instance

Connect to the Ubuntu instance using ssh.

``` bash
ssh -i keypair.pem ubuntu@<EC2-PUBLIC-IP>
```

**Screenshot: EC2 Connection**

![EC2 Connection](screenshots/02.connection.png)

### Step 3: Create the Apache Installation Script

Create the installation script:

```bash
mkdir -p ec2-apache-web-server/scripts
cd ec2-apache-web-server/scripts
nano install_apache.sh
chmod +x install_apache.sh
./install_apache.sh
```

**What this script does:**

- Updates the package repository.
- Installs Apache2.
- Enables Apache to start automatically at boot.
- Starts the Apache service.
- Checks whether Apache is running.

**Screenshot: Apache Installation**

![Apache Installation](screenshots/03.install-apache.png)

### Step 4: Verify Apache Installation

Check the Apache version:

```bash
apache2 -v
```
**Screenshot: Apache Service Status**

![Apache Status](screenshots/04.apache-status.png)

If the service is running, open the EC2 public IP address in your browser:

```text
http://YOUR_EC2_PUBLIC_IP
```

You should see the default Apache2 Ubuntu welcome page.

**Screenshot: Default Apache Page**

![Default Apache Page](screenshots/05.default-apache-page.png)

### Step 5: Create the Website Deployment Script

Create the deployment script:

```bash
cd ..
mkdir -p website
cd website
nano index.html
nano style.css
cd ..
nano deply_website.sh
chmod +x deply_website.sh
./deply_website.sh
```
![Website Deployment](screenshots/06.deploy-website.png)

**What this script does:**

- Copies website files from the project directory.
- Places the files inside Apache's default document root.
- Makes the custom website available through Apache.

**Screenshot: Custom Website**

![Website Deployment](screenshots/07.custom-website.png)

The custom website should now be displayed.

## Future Improvements

- Connect a custom domain name.
- Automate deployment using CI/CD pipelines.
- Configure server monitoring and logging.
- Improve Bash scripts with error handling and validation.

## Author

**Yash Ajay Jain**

MCA Student | Aspiring AWS Cloud & DevOps Engineer

GitHub: [DevOpsbyYash](https://github.com/DevOpsbyYash)

---

**Project Status:** Completed

*This is a beginner-level AWS and Linux practical project created to understand EC2, Apache Web Server administration, and Bash automation.*