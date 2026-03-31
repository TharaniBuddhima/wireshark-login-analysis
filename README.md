# Login Traffic Analysis using Wireshark

## 📌 Objective
The objective of this project is to analyze login traffic and identify how credentials are transmitted over a network.

## 🛠️ Tools Used
- Wireshark


## 🧪 Methodology

### 1. Packet Capture
Network traffic was captured using Wireshark by monitoring the loopback interface during a login attempt.

### 2. Traffic Generation
Two different login scenarios were used:
- Custom login page (login.php)
- DVWA login system


## 🔍 Analysis Performed

### 🌐 Custom Login Analysis
A custom login page was created to simulate authentication.
A POST request to `/login.php` was observed.

The request contained form data including:
- Username
- Password

This confirms that login credentials were transmitted through the network.

### 🌐 DVWA Login Analysis
Login activity from DVWA was captured and analyzed.

Observed:
- Requests to `/dvwa/login.php`
- Login credentials transmitted via HTTP

Filtering was required to isolate DVWA traffic from background browser activity.

### 🔗 TCP Stream Analysis
TCP Stream analysis was used to view the full communication between client and server.

The stream showed:
- Login request data
- Server response

This helped in understanding how data flows during authentication.


## 📸 Screenshots

### Custom Login Request
![POST](images/post.png)

### DVWA Login Request
![dvwaPOST](images/dvwaPOST.png)

### TCP Stream
![loginTraffic](images/loginTraffic.png)

![dvwaTCP](images/dvwaTCP.png)


## 🔐 Security Insight
- Credentials transmitted over HTTP are not encrypted  
- Attackers can capture sensitive information  
- Secure protocols like HTTPS are required to protect user data  


## ✅ Conclusion
This project demonstrates how login traffic can be analyzed using Wireshark.
It highlights the risks of transmitting credentials over insecure protocols and emphasizes the importance of encryption.

