# Web Application Security Basics — DVWA & Burp Suite

## Overview

This project documents a hands-on web application security lab performed in a controlled local environment using Damn Vulnerable Web Application (DVWA) and Burp Suite.

The objective was to identify and demonstrate basic web application vulnerabilities, inspect HTTP requests, and propose appropriate mitigation techniques.

## Objectives

* Demonstrate Reflected Cross-Site Scripting (XSS)
* Demonstrate SQL Injection
* Intercept and inspect HTTP requests using Burp Suite
* Analyze the observed requests
* Recommend mitigation techniques
* Document findings with screenshots

## Lab Environment

| Component              | Details                      |
| ---------------------- | ---------------------------- |
| Operating System       | Kali Linux                   |
| Vulnerable Application | DVWA                         |
| Web Proxy              | Burp Suite Community Edition |
| Container Platform     | Docker                       |
| Database               | MariaDB                      |
| Target                 | Local DVWA environment       |
| Target Address         | `127.0.0.1`                  |

## Vulnerabilities Tested

### 1. Reflected XSS

A harmless XSS test payload was submitted to the local DVWA application:

```html
<script>alert('XSS Test')</script>
```

### Result

The browser displayed an `XSS Test` alert, demonstrating that user-controlled input was reflected and interpreted as JavaScript in the intentionally vulnerable lab application.

### Mitigation

* Validate user input.
* Properly encode output according to its context.
* Avoid unsafe DOM operations with untrusted data.
* Apply an appropriate Content Security Policy.
* Use framework features that safely escape output.

---

### 2. SQL Injection

A SQL Injection test was performed against the local DVWA SQL Injection module using:

```text
1' OR '1'='1
```

### Result

The crafted input changed the behavior of the vulnerable database query and could return multiple records instead of the expected single record.

### Mitigation

* Use prepared statements.
* Use parameterized SQL queries.
* Validate input.
* Apply least-privilege database permissions.
* Avoid displaying detailed database errors to users.

## Burp Suite Testing

Burp Suite Proxy was used to intercept and inspect HTTP traffic between the browser and the local DVWA application.

Example requests included:

```http
GET /vulnerabilities/xss_r/...
Host: 127.0.0.1
```

and:

```http
GET /vulnerabilities/sqli/...
Host: 127.0.0.1
```

The requests were inspected in Burp Proxy and HTTP History.

## Screenshots

### DVWA Environment

![DVWA Environment](screenshots/01-dvwa-running.pn

### XSS Finding

![XSS Result](screenshots/02-xss-result.png)

### Burp XSS Request

![Burp XSS Request](screenshots/03-burp-xss-request.png)

### SQL Injection Finding

![SQL Injection Result](screenshots/04-sqli-result.png)

### Burp SQL Injection Request

![Burp SQL Injection Request](screenshots/05-burp-sqli-request.png)

### Burp HTTP History

![Burp HTTP History](screenshots/06-burp-http-history.png)

## Key Learning Outcomes

* Understanding basic web application vulnerabilities
* Identifying reflected XSS behavior
* Understanding SQL Injection behavior
* Intercepting HTTP traffic with Burp Suite
* Reading HTTP requests and parameters
* Understanding secure coding and mitigation techniques
* Working safely with intentionally vulnerable applications

## Ethical Use

This project was performed only against a deliberately vulnerable local DVWA environment for educational and cybersecurity training purposes.

The techniques documented here should not be used against systems without explicit authorization.

## Conclusion

The lab provided practical experience in identifying XSS and SQL Injection vulnerabilities and analyzing their HTTP traffic using Burp Suite. It also demonstrated the importance of input validation, output encoding, parameterized queries, and secure application design.
