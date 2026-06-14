# 💉 SQL Injection Tools

## Automated Scanners

| Tool | Description |
|------|-------------|
| **sqlmap** | The gold standard — automatic SQL injection & database takeover |
| **NoSQLMap** | Automated NoSQL database enumeration and exploitation |
| **SQLiScanner** | Automatic SQLi with Charles and sqlmap API |
| **sqliv** | Massive SQL injection vulnerability scanner |
| **nosqli** | NoSQL injection CLI tool for MongoDB |
| **waybackSqliScanner** | Grab URLs from Wayback Machine → test GET params for SQLi |

## Burp Suite Integrations

| Tool | Description |
|------|-------------|
| **SleuthQL** | Parse Burp history to discover potential SQLi points for sqlmap |
| **sqli-hunter** | HTTP/HTTPS proxy + sqlmap API wrapper |
| **burp-to-sqlmap** | Run sqlmap on Burp Suite bulk requests |
| **BurpSQLTruncSanner** | BurpSuite plugin for SQL Truncation vulnerabilities |

## Blind & Time-Based

| Tool | Description |
|------|-------------|
| **andor** | Blind SQL Injection tool written in Go |
| **Blinder** | Python library to automate time-based blind SQLi |

## MSSQL / Active Directory

| Tool | Description |
|------|-------------|
| **mssqlproxy** | Lateral movement via compromised MSSQL through socket reuse |
| **mssqli-duet** | Extract AD domain users from MSSQL via RID brute-forcing |
| **ESC** | Evil SQL Client — interactive .NET SQL console for data exfiltration |

## Quick SQLi Cheatsheet

```sql
-- Basic detection
' OR '1'='1
' OR 1=1--
" OR "1"="1

-- UNION-based
' UNION SELECT NULL--
' UNION SELECT NULL,NULL--
' ORDER BY 3--

-- Boolean-based blind
' AND 1=1--  (true)
' AND 1=2--  (false)

-- Time-based blind (MySQL)
' AND SLEEP(5)--

-- Error-based (MySQL)
' AND EXTRACTVALUE(1, CONCAT(0x7e, (SELECT version())))--
```
