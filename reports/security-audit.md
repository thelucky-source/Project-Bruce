# Project Bruce – Security Audit Report

## 1. Audit Scope
- Environment: Local VMware lab
- Target: Ubuntu Server
- Testing machine: Kali Linux
- Audit type: Defensive security validation

## 2. Security Controls

| Control | Result |
|---|---|
| Root SSH login | Disabled |
| SSH password authentication | Disabled |
| SSH key authentication | Enabled |
| UFW firewall | Active |
| Default incoming policy | Deny |
| SSH access | Restricted to Kali IP |
| Fail2Ban | Active |
| Automatic updates | Enabled |
| SSH configuration syntax | Valid |

## 3. Network Security Testing

### Full TCP Port Scan

Command:
`nmap -sT -p- <SERVER_IP>`

| Parameter | Result |
|---|---|
| TCP ports scanned | 65,535 |
| Open ports | 1 |
| Filtered ports | 65,534 |
| Open service | SSH (22/tcp) |
| Scan duration | 105.92 seconds |

## 4. Fail2Ban Configuration

| Setting | Value |
|---|---|
| Max retries | 5 |
| Find time | 600 seconds |
| Ban time | 600 seconds |
| SSH jail | Active |

## 5. Findings

- Only SSH was accessible from Kali during the scan.
- All other scanned TCP ports were filtered.
- SSH configuration syntax validation passed.
- No reboot was required at the time of checking.

## 6. Limitations

- Actual Fail2Ban banning was not tested.
- UDP ports were not included in the full TCP scan.
- Access from an unauthorized source IP was not tested.
- AWS deployment has not been implemented.

## 7. Conclusion

The local server hardening controls were configured
and verified within the authorized virtual lab.

## 8. Future Improvements

- Validate firewall restrictions from another VM.
- Test Fail2Ban enforcement in the lab.
- Deploy a hardened server on AWS.
- Configure CloudWatch monitoring.
