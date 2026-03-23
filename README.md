# Splunk Detection Queries

This repository contains SPL (Search Processing Language) queries used for threat detection and log analysis.

---

## Failed Login Detection

### Description
Detect multiple failed login attempts that may indicate a brute force attack.

### SPL Query
```
index=windowslogs EventID=4625
| stats count by AccountName, SourceIp
```

### Use Case
Identify accounts being targeted by repeated failed login attempts.

---

## Process Creation Monitoring

### Description
Monitor process creation events to detect suspicious or malicious activity.

### SPL Query
```
index=windowslogs EventID=1
| table _time ParentProcessId ProcessId CommandLine
```
| table _time ParentProcessId ProcessId CommandLine

### Use Case
Analyse process behaviour and identify unusual command-line execution.

---
