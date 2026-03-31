# Login Traffic Analysis using Wireshark

## 📌 Objective
The objective of this project is to analyze login traffic and identify how credentials are transmitted over a network.

## 🛠️ Tools Used
- Wireshark


## 🧪 Methodology

### 1. Packet Capture
Network traffic was captured using Wireshark by monitoring the loopback interface during a login attempt.

### 2. Traffic Generation
A custom login page was used to simulate user authentication.
The login form submitted credentials to login.php using the POST method.


## 🔍 Analysis Performed

### 🌐 HTTP POST Analysis
HTTP traffic was filtered to identify login requests.
A POST request to `/login.php` was observed.

The request contained form data including:
- Username
- Password

This confirms that login credentials were transmitted through the network.

### 🔗 TCP Stream Analysis
TCP Stream analysis was used to view the full communication between client and server.

The stream showed:
- Login request data
- Server response

This helped in understanding how data flows during authentication.


## 📸 Screenshots

### HTTP POST Request
![POST](images/post.png)

### TCP Stream
![loginTraffic](images/loginTraffic.png)


## 🔐 Security Insight
- Credentials transmitted over HTTP are not encrypted  
- Attackers can capture sensitive information  
- Secure protocols like HTTPS are required to protect user data  


## ✅ Conclusion
This project demonstrates how login traffic can be analyzed using Wireshark.
It highlights the risks of transmitting credentials over insecure protocols and emphasizes the importance of encryption.

