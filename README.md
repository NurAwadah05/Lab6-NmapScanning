# Lab6-NmapScanning
### Step 1: Update Kali Linux

The Kali Linux package repositories were updated using the
`sudo apt update` command to ensure the package information
was up to date before performing the scanning activity.

![Kali Update](01-kali-update.png)

### Step 2: Set Up HTTP Server

A local HTTP server was created using Python on Kali Linux. The server was configured to listen on port 8000.
The output confirmed that the HTTP server was running successfully on port 8000. This server was prepared as the target for the Nmap scanning activity.

![HTTP Server](02-http-server.png)
