# Nmap Troubleshooting Guide

## 1. Nmap Command Not Found
**Problem:** The terminal displays `nmap: command not found`.

**Solution:**
```bash
sudo apt update
sudo apt install nmap
```

## 2. Permission Denied
**Problem:** Some scan types require additional privileges.

**Solution:**
```bash
sudo nmap -O 127.0.0.1
```

## 3. Host Seems Down
**Problem:** Nmap reports that the target host is down.

**Solution:**
- Verify the target IP address.
- Check the network connection.
- Check firewall settings.
- Confirm that the target is active.

## 4. No Open Ports Found
**Problem:** Nmap does not identify any open ports.

**Solution:**
- Verify that the target has active services.
- Check the selected target address.
- Review firewall configurations.

## 5. Slow Scanning
**Problem:** A scan takes longer than expected.

**Solution:**
- Use a smaller port range.
- Use a fast scan where appropriate.
- Scan only authorized targets.

## Best Practices
- Always obtain permission before scanning.
- Keep Nmap updated.
- Use appropriate scan options.
- Save scan results.
- Document findings.
- Avoid unnecessary scanning of production systems.
