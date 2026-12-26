# Project-Bruce
Linux Server Hardening and Security Audit using Ubuntu, Kali Linux, UFW and Fail2Ban .

# 🛡️ Project Bruce – Linux Server Hardening

## Project Overview
Project Bruce is a hands-on cybersecurity project focused
on securing an Ubuntu Linux server against unauthorized access.

## Objectives
- Secure SSH authentication
- Restrict incoming network traffic
- Reduce the server attack surface
- Configure brute-force protection
- Enable automatic security updates
- Validate security controls using Nmap

## Lab Environment

| Component | Technology |
|---|---|
| Server | Ubuntu 26.04.1 LTS |
| Testing Machine | Kali Linux |
| Virtualization | VMware Workstation |
| Firewall | UFW |
| Intrusion Prevention | Fail2Ban |
| Remote Access | OpenSSH |
| Security Testing | Nmap |

## Implemented Security Controls

- [x] Root SSH login disabled
- [x] Password authentication disabled
- [x] SSH key authentication enabled
- [x] Default incoming traffic denied
- [x] SSH access restricted to Kali Linux
- [x] Fail2Ban configured
- [x] Automatic security updates enabled
- [x] Unnecessary services disabled

## Fail2Ban Configuration

| Parameter | Value |
|---|---|
| Max Retry | 5 |
| Find Time | 600 seconds |
| Ban Time | 600 seconds |
| SSH Jail | Active |

## Network Security Testing

### Full TCP Port Scan

Command:
`nmap -sT -p- <SERVER_IP>`

### Scan Results

| Parameter | Result |
|---|---|
| TCP Ports Scanned | 65,535 |
| Open Ports | 1 |
| Filtered Ports | 65,534 |
| Open Service | SSH |
| SSH Port | 22 |

## Security Audit Status

- SSH Configuration: Passed
- Firewall Configuration: Verified
- Automatic Updates: Enabled
- TCP Port Scan: Passed
- Fail2Ban Jail: Active

Actual Fail2Ban banning has not yet been tested.

## Future Scope

- AWS EC2 deployment
- IAM role configuration
- Security Groups
- Private subnet architecture
- CloudWatch monitoring

## Conclusion

The local Linux server hardening implementation was
successfully completed and validated through network
security testing from Kali Linux.

## Disclaimer

This project was performed in a private, authorized
virtual lab for educational purposes only.

## License

MIT License
