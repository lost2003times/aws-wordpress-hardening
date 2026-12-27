# AWS WordPress Hardening and Monitoring

Deploying a WordPress site on AWS, scanning it, fixing what the scans found, and monitoring it.

Coursework for the Cloud Architecture and Security module of the MSc in Cyber Security at National College of Ireland (July 2026), done in a team of two. This is a write-up. The site's address, IP and account details are left out.

## Setup

- One Amazon EC2 `t3.small` server running Amazon Linux
- Apache, PHP-FPM, WordPress and MariaDB
- An Elastic IP, with HTTPS from Let's Encrypt using Certbot
- AWS KMS for encryption and key management

Three ports were open:

| Port | Use | Open to |
| --- | --- | --- |
| 22 | SSH | Admin IP only |
| 80 | HTTP | Public, for redirection |
| 443 | HTTPS | Public |

## Testing

| Tool | Used for |
| --- | --- |
| Nmap | Finding open ports |
| Nikto | Web server misconfigurations and missing headers |
| WPScan | WordPress checks |
| Nessus | Vulnerability scanning |
| Wireshark | Traffic analysis |

## What was found and fixed

| Finding | Fix | Checked by |
| --- | --- | --- |
| Apache version shown | `ServerTokens Prod`, `ServerSignature Off` | Only the generic server name is returned |
| PHP version shown | `expose_php = Off` | `X-Powered-By` header is gone |
| Directory listing | Disabled indexing in Apache | Returns 403 |
| WordPress `readme.html` public | Removed | Returns 404 |
| HTTP TRACE enabled | `TraceEnable Off` | Returns 405 |
| Missing security headers | Added the headers below | Retested |

Headers added: `Strict-Transport-Security`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy` and `Permissions-Policy`.

WordPress also got security plugins for firewalling, login limits and stronger authentication.

## Final scan

| Critical | High | Medium | Low | Informational |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 13 |

This is the last Nessus scan. It doesn't mean the site has no vulnerabilities, only that this scan found none above informational.

## Monitoring

- **CloudWatch** alarms on server usage, sent out through **SNS**
- **Datadog** dashboard for server health
- **GuardDuty** enabled for threat detection, with limits set by the AWS Academy lab account
- **CloudTrail** event history for API activity

## Limitations

- **No Content Security Policy.** Nessus reported it missing. It was left out because a wrong policy could break the WordPress theme and plugins.
- Everything ran on one server, so there was no failover.
- The lab account restricted some AWS features.
- Next steps would be AWS WAF and a high-availability setup.
