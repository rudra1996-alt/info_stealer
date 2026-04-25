📌 Description:
This project demonstrates a cybersecurity lab experiment focused on understanding how modern browsers store and protect sensitive user data such as saved credentials, clipboard content, and system information.

The project was developed using Python and executed in a controlled lab environment to study data encryption mechanisms, local storage risks, and endpoint security weaknesses.

⚠️ This project is intended strictly for educational and defensive cybersecurity purposes.

🎯 Objectives:
-Understand how browsers store encrypted credentials
-Analyze local data storage (SQLite databases)
-Study encryption/decryption mechanisms (AES & DPAPI)
-Identify potential risks if a system is compromised
-Demonstrate importance of endpoint security


⚙️ Features:
-🔐 Analysis of browser credential storage (Chrome)
-🧠 Understanding of AES encryption & Windows DPAPI
-📋 Clipboard data inspection (for security awareness)
-💻 System information analysis (platform, IP, hardware)
-📊 Structured output for analysis and reporting


🧪 Lab Environment:
-OS: Windows (for Chrome + DPAPI testing)
-Language: Python
-Environment: Isolated lab / VM setup
-Browser: Google Chrome


🧰 Technologies Used:
-Python (os, json, sqlite3, base64, platform, socket)
-Cryptography (PyCryptodome – AES)
-Windows API (win32crypt)
-Requests library
-SQLite (browser data storage)


🔍 Key Learnings:
-How browsers encrypt and store sensitive data locally
-Role of OS-level encryption (DPAPI) in protecting credentials
-Risks associated with local system compromise
-Importance of strong endpoint security practices


⚠️ Security Risks Identified:
-Sensitive data can be exposed if system access is compromised
-Clipboard may temporarily store confidential information
-Local storage can become a target without proper protection


🛡️ Security Recommendations:
-Use strong system authentication (passwords/biometrics)
-Enable full disk encryption (e.g., BitLocker)
-Avoid saving sensitive credentials in browsers
-Use secure password managers
-Keep OS and applications updated
-Restrict unauthorized system access


🚫 Disclaimer:

This project is created strictly for:
-Educational purposes
-Cybersecurity research
-Ethical learning in controlled environments


❗ Do NOT use this code on systems without proper authorization.
Unauthorized use may be illegal and unethical.


👨‍💻 Author:
Rudra Prakash Pattanaik
