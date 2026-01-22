# Web Directory Enumeration & Authentication Testing Lab

> ⚠️ **Educational Use Only**
>
> This project is intended strictly for **learning, research, and defensive cybersecurity training**.
> It demonstrates common web attack techniques so that security professionals can better
> **detect, prevent, and defend** against them.
>
> Use only on systems you own or have **explicit written authorization** to test.

---

## 📌 Overview

This repository contains two Python scripts that simulate common **web application attack techniques**:

1. **Directory Enumeration**
2. **Authentication Brute-Force Simulation**

The goal is to help security practitioners understand how attackers discover hidden resources
and attempt credential abuse — and how defenders can stop them.

---

## 🧠 Learning Objectives

By studying this project, you will understand:

- How attackers enumerate hidden web directories
- How weak authentication mechanisms are abused
- Why rate limiting and account lockouts matter
- How web logs can reveal brute-force activity
- Defensive controls recommended by OWASP

---

## 📂 Project Components

### 📁 `directories.py` — Directory Enumeration Simulation

Simulates how attackers discover hidden directories by sending HTTP requests to common paths.

**Security concepts demonstrated:**
- Forced browsing
- Poor access control
- Information disclosure via HTTP responses

**Defensive takeaways:**
- Disable directory listing
- Protect sensitive paths with authentication
- Use Web Application Firewalls (WAFs)
- Monitor excessive 404/200 request patterns

---

### 🔐 `bruteforce.py` — Authentication Brute-Force Simulation

Demonstrates how attackers attempt repeated login requests using password lists.

**Security concepts demonstrated:**
- Credential stuffing
- Weak password policies
- Insecure login error handling

**Defensive takeaways:**
- Implement rate limiting
- Use account lockouts
- Apply CAPTCHA after failed attempts
- Avoid verbose login error messages
- Enable MFA

---

## 🛡️ OWASP Alignment

This project aligns with the following OWASP Top 10 risks:

- **A2: Broken Authentication**
- **A5: Security Misconfiguration**
- **A7: Identification and Authentication Failures**

---

## 🔍 Detection & Monitoring

Security teams can detect similar activity by monitoring:

- High-volume requests to non-existent paths
- Repeated authentication attempts from a single IP
- Abnormal login failure rates
- Suspicious User-Agent strings

---

## 🏗️ Use Case in Cybersecurity Training

This lab is useful for:

- Blue Team training
- SOC analyst practice
- Web application security testing
- Understanding attacker behavior
- Building detection rules

---

## 👨‍💻 Author

**Rabson Sayenda**  
Cybersecurity | Web & API Security | Ethical Hacking  
GitHub: https://github.com/cy-rabson-sayenda

---

## 📜 Disclaimer

This code is provided for **educational purposes only**.
The author is not responsible for misuse or illegal activity.
