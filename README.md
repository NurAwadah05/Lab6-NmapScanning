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

### Step 3: Nmap Service Version Detection

The Nmap service version detection scan was performed against the local machine 

**Observation:**
- The target host (127.0.0.1) was found to be up.
- Nmap scanned 1,000 TCP ports.
- All 1,000 scanned ports were found to be closed.
- No open services were detected during the scan.

The scan successfully identified the local host status and checked the available TCP ports. However, no open ports or running services were detected.

![Nmap Service Version Scan](03-nmap-service-version.png)

### Step 4: Nmap Verbose Scan

The Nmap verbose scan was performed against the local machine
The verbose option provides additional details about the scanning process, including the target host and scanning progress.

![Nmap Verbose Scan](04-nmap-verbose.png)

### Step 5: Nmap TCP Connect Scan

The Nmap TCP Connect Scan was performed against the local machine 
- The target host (127.0.0.1) was found to be up.
- Nmap scanned 1,000 TCP ports.
- All 1,000 ports were found to be closed.
- No open ports were detected.
- The scan reported connection refused for the closed ports.
The TCP Connect Scan successfully checked the TCP ports on the local machine. All scanned ports were closed, indicating that no services were listening on those ports.

![Nmap TCP Connect Scan](05-nmap-tcp-connect.png)

### Comparison of Nmap Scan Results

The three scans produced different outputs:

- `-sV`: Detects service versions.
- `-v`: Displays detailed scanning information.
- `-sT`: Performs a TCP Connect Scan.

All three scans showed that the host was up, but all 1,000 scanned ports were closed.

### Step 6: Scan First 100 Ports

The first 100 TCP ports of scanme.nmap.org were scanned 
- The target host was up.
- Ports 21 (FTP), 22 (SSH), and 80 (HTTP) were open.
- 88 ports were filtered.
- Other detected ports were closed.

![First 100 Ports Scan](06-nmap-first-100-ports.png)

### Step 7: Scan Ports 1–1000

The first 1,000 TCP ports of scanme.nmap.org were scanned 
- The target host was up.
- Ports 21 (FTP), 22 (SSH), and 80 (HTTP) were open.
- 8 ports were closed.
- 989 ports were filtered.

![Ports 1-1000 Scan](07-nmap-ports-1-1000.png)

### Step 8: Nmap Help

The `nmap --help` command was used to display the available Nmap commands, scanning options, and their functions.

![Nmap Help](08-nmap-help.png)

### Step 9: Nmap Fast Scan

The Nmap Fast Scan was performed on scanme.nmap.org using the following command:

```bash
nmap -F scanme.nmap.org
```

**Observation:**

The `-F` option scans fewer ports than the default scan, allowing Nmap to perform a faster scan.

![Nmap Fast Scan](09-nmap-fast-scan.png)

### Conclusion

This lab introduced different Nmap scanning techniques, including service version detection, verbose scanning, TCP Connect scanning, and port scanning. The activity also explored additional Nmap features using the help command.
