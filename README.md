# Incident Response and Security Breach Simulation

## Overview

This project simulates a security incident involving repeated failed login attempts and privilege escalation on a Kali Linux system. The objective was to detect, analyze, and respond to the incident using system authentication logs.

---

## Objectives

- Simulate unauthorized access attempt
- Detect suspicious login activity
- Analyze authentication logs
- Classify incident severity
- Perform containment and recovery
- Document incident response process

---

## Tools Used

- Kali Linux
- journalctl (Log Analysis)
- Linux Authentication Logs

---

## Incident Summary

Multiple failed authentication attempts were detected targeting the root account. The activity was identified as a brute force privilege escalation attempt.

Log evidence was obtained using:

sudo journalctl | grep "authentication failure"

---

## Incident Response Steps

### Detection

Analyzed system logs using journalctl.

### Analysis

Identified repeated failed root login attempts.

### Classification

Incident classified as:

- Privilege Escalation Attempt
- Brute Force Attack
- High Severity

### Containment

Verified system access and monitored activity.

### Eradication

Confirmed no unauthorized access present.

### Recovery

Ensured system integrity and security.

---

## Evidence

Example Log:

Feb 16 authentication failure user=root

---

## Lessons Learned

- Importance of log monitoring
- Early detection prevents compromise
- Privileged account protection is critical

---

## Recommendations

- Enable Fail2Ban
- Use strong passwords
- Enable MFA
- Monitor logs regularly

---

## Conclusion

The incident response process successfully detected and analyzed a simulated security incident without system compromise.

---

## Author : Odai Wahib
Security Incident Response Lab Project
