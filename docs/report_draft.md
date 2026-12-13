# Report Draft

## Chapter 1: Introduction

### 1.1 Background
Computer systems record events such as logins, failed logins and access denials in log files. These logs are an important source of evidence in cyber security, because they show what happened on a system and when. However, logs are large and written in different formats, so reviewing them by hand is slow and suspicious activity can be missed.

### 1.2 Problem statement
Security analysts cannot read every log line, and patterns such as repeated failed logins are easy to overlook among thousands of normal events. This project addresses that problem by building a rule-based tool that reads a log file, detects suspicious patterns and produces alerts with supporting evidence.

### 1.3 Aim and objectives
Aim: to design, build and evaluate a Python-based security log analyzer that detects selected suspicious patterns and produces clear, traceable alerts.

Objectives:
1. Review credible sources on log analysis and incident detection.
2. Create a synthetic log dataset with a label file.
3. Build a parser that validates and normalises log records.
4. Implement at least four configurable detection rules.
5. Generate alerts with ID, timestamp, rule, severity, affected entity and evidence.
6. Store results in SQLite and show a summary.
7. Test the system and evaluate it with precision, recall, F1-score, false-positive rate and processing time.

### 1.4 Research questions
- RQ1: How well can a small set of rule-based checks detect the suspicious patterns in the test dataset?
- RQ2: Which false positives and false negatives appear, and how do the thresholds cause them?
- RQ3: How does processing time grow as the number of records increases?
- RQ4: What are the limits of evaluating a detection tool on synthetic data?

### 1.5 Scope
Included: one documented CSV log format, input validation, at least four rules, alert generation, SQLite storage, a command-line summary, testing and evaluation. Not included: monitoring real systems, automatic blocking of users, or claiming that an alert proves an attack.

### 1.6 Significance
The project shows, at a small scale, how log analysis and alerting work, and it gives a transparent tool whose every alert can be traced back to a rule and to the log lines that triggered it.

## Chapter 2: Literature Review

### 2.1 Security logs and incident detection
NIST SP 800-61 Rev. 2 describes the incident response lifecycle and treats detection and analysis of security events as a core phase. Logs are one of the main inputs to that phase, which is why a tool that processes them supports incident detection.

### 2.2 Rule-based detection and attacker techniques
The MITRE ATT&CK knowledge base catalogues attacker tactics and techniques, including brute-force attempts against credentials. This gives a common vocabulary for naming my rules, for example repeated failed logins as a sign of password guessing.

### 2.3 Real-world log structure
Microsoft's Windows security auditing documentation shows that real authentication logs contain fields such as event type, account name, source address and time. This supports my choice of normalised fields: timestamp, source, event type, username, source IP and message.

### 2.4 Tools used
The Python logging documentation explains how log records are structured, and the SQLite documentation describes a lightweight database that needs no server. These make Python and SQLite suitable for a small, self-contained prototype.

### 2.5 Comparison of sources
See docs/literature_matrix.md for the comparison of strengths, weaknesses and relevance of each source.

### 2.6 Gap addressed by this project
The sources describe frameworks, techniques and tools, but do not provide a small, explainable, testable analyzer whose results can be measured. This project fills that gap at prototype level.