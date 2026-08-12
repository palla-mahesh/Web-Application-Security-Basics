# Mitigation Recommendations

## 1. Cross-Site Scripting (XSS)

### Finding

The DVWA application accepted user-controlled input and reflected it into the web response without adequate protection.

### Recommended Controls

1. Validate input where appropriate.
2. Apply context-aware output encoding.
3. Avoid unsafe HTML insertion methods such as `innerHTML` for untrusted content.
4. Implement a suitable Content Security Policy.
5. Use secure framework features for automatic output escaping.

### Expected Security Benefit

These controls reduce the possibility of attacker-controlled scripts being executed in a user's browser.

---

## 2. SQL Injection

### Finding

The vulnerable DVWA SQL Injection module allowed crafted input to alter the intended database query behavior.

### Recommended Controls

1. Use prepared statements.
2. Use parameterized queries.
3. Validate input according to expected data types.
4. Apply least-privilege permissions to database accounts.
5. Avoid exposing detailed database errors to users.

### Expected Security Benefit

Parameterized database access separates SQL commands from user-supplied data and significantly reduces SQL Injection risk.

---

## 3. General Web Application Security

Additional recommended practices include:

- Secure session management
- Strong authentication and authorization
- HTTPS/TLS
- Secure cookie attributes
- Centralized logging and monitoring
- Regular vulnerability testing
- Dependency updates
- Security-focused code reviews

## Conclusion

The XSS and SQL Injection findings demonstrate why user input must never be trusted by default. Proper output encoding, parameterized database queries, secure configuration, and regular security testing are important controls for reducing web application vulnerabilities.