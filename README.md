# Ftp-Server-for-Private-Network
# Windows IIS FTP Server Deployment

## Objective
To design, configure, and secure a File Transfer Protocol (FTP) server using Internet Information Services (IIS) on Windows Server. This project demonstrates system administration, network configuration, and server security principles.

## Use Case
For private network testing.

## Architecture & Topology
[Insert an image of your network diagram here. You can use free tools like Draw.io to map out the client, server, and firewall.]

## Prerequisites
* Windows Server (2019/2022) or Windows 10/11 Pro
* Administrator Privileges
* PowerShell

## Configuration Steps
1. **Server Setup:** Installed the IIS Web Server role and FTP Server features.
2. **Site Creation:** Bound the FTP site to port 21 and defined the physical path for the root directory.
3. **Authentication:** Disabled Anonymous access and configured Basic Authentication.
4. **Authorization:** Set specific read/write permissions for dedicated FTP user groups.
5. **Firewall Rules:** Configured Windows Defender Firewall to allow inbound traffic on Port 21 and the passive port range.

## Security Enhancements
* Implemented FTP over SSL (FTPS) using a self-signed certificate to encrypt data in transit.
* Configured FTP User Isolation to restrict users to their own directories.

## Automation (Optional)
The `scripts/` directory contains a PowerShell script (`Setup-FTPServer.ps1`) to automate the installation of the IIS FTP roles.
