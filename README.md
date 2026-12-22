🚀✨ PROJECT TITLE ✨🚀


AWS EC2 Practical Project

Project Overview

This project demonstrates how to launch an AWS EC2 Ubuntu instance, configure security groups, connect to the server using MobaXterm, install Apache Web Server, and host a personal portfolio website.

Technologies Used

- Amazon Web Services (AWS)
- Amazon EC2
- Ubuntu Linux
- MobaXterm
- Apache Web Server
- HTML
- GitHub


1. Launch EC2 Instance

Steps Performed

1. Logged in to AWS Management Console.
2. Opened Amazon EC2 Dashboard.
3. Selected Launch Instance.
4. Chose Ubuntu Server as the Operating System.
5. Selected Instance Type.
6. Created and downloaded Key Pair (.pem).
7. Configured Network Settings.
8. Launched the EC2 Instance.
9. Verified that the Instance was Running.

Result

Successfully launched an Ubuntu EC2 instance on AWS.


2. Security Group Configuration

Inbound Rules

Type| Protocol| Port| Purpose
SSH| TCP| 22| Remote Server Access
HTTP| TCP| 80| Website Access

Steps Performed

1. Opened EC2 Dashboard.
2. Selected Security Groups.
3. Configured SSH inbound rule.
4. Configured HTTP inbound rule.
5. Saved the Security Group rules.

Result

Successfully configured Security Group to allow SSH connection and public HTTP website access.


3. SSH Connection Using MobaXterm

Steps Performed

1. Opened MobaXterm on Windows PC.
2. Selected SSH connection.
3. Entered the EC2 Public IPv4 Address.
4. Entered Username: ubuntu.
5. Configured Port: 22.
6. Selected the downloaded ".pem" private key.
7. Connected to the Ubuntu EC2 instance.

Result

Successfully connected to the AWS EC2 Ubuntu server using SSH through MobaXterm.


4. Linux Commands

Commands Performed

1. Update Package List

sudo apt update

2. Upgrade Installed Packages

sudo apt upgrade -y

3. Check Current User

whoami

4. Check Current Directory

pwd

5. List Files and Directories

ls

6. Check Server IP

hostname -I

Result

Successfully executed basic Linux commands on the Ubuntu EC2 instance.


5. Apache Web Server Installation

Commands Performed

1. Install Apache

sudo apt install apache2 -y

2. Start Apache Service

sudo systemctl start apache2

3. Check Apache Status

sudo systemctl status apache2

4. Enable Apache on Boot

sudo systemctl enable apache2

Result

Successfully installed and started Apache Web Server on the AWS EC2 Ubuntu instance.

Apache service is running successfully.


6. Website Hosting on AWS EC2

Steps Performed

1. Opened the Apache web directory.
2. Created an HTML portfolio file.
3. Edited the website using Nano editor.
4. Saved the HTML file as "index.html".
5. Used Apache to serve the website.
6. Opened the EC2 Public IPv4 address in a web browser.
7. Verified that the portfolio website was live.

Commands Used

sudo nano /var/www/html/index.html

Website URL

http://13.203.228.249

Result

Successfully hosted a personal portfolio website on an AWS EC2 Ubuntu server using Apache Web Server.


7. Practical Screenshots

The following screenshots demonstrate the practical work completed in this project.

1. EC2 Instance Running
2. Security Group Inbound Rules
3. MobaXterm SSH Connection
4. Ubuntu Linux Terminal
5. Apache Web Server Running
6. Live Portfolio Website

Result

Screenshots provide visual proof of the AWS EC2 practical implementation.


8. Project Documentation

Project Summary

In this project, I successfully:

- Launched an Ubuntu EC2 instance on AWS.
- Configured Security Groups.
- Connected to EC2 using MobaXterm and SSH.
- Executed Linux commands.
- Installed and configured Apache Web Server.
- Created a personal portfolio website using HTML.
- Hosted the website on AWS EC2.
- Verified the website using its Public IPv4 address.

Skills Learned

- AWS Cloud Computing
- Amazon EC2
- Ubuntu Linux
- SSH Connection
- Security Group Configuration
- Apache Web Server
- HTML Website Hosting
- GitHub Documentation

Conclusion

This project helped me gain practical knowledge of AWS EC2, Linux server management, and website hosting.
