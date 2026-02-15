# SOC-Home-Lab-Deployment

Virtualized Ubuntu Server lab built for SOC log analysis and incident response simulation.

---

## Objective

Deploy a personal Ubuntu Server environment to simulate real-world Security Operations Center (SOC) workflows, including secure remote access, network configuration, and structured service troubleshooting.

---

## Environment Specifications

- Host Machine: Windows Laptop (32GB RAM)
- Hypervisor: Oracle VirtualBox 7.2.6
- Guest OS: Ubuntu Server 24.04 LTS
- RAM Allocated: 4096 MB
- CPUs Allocated: 2
- Disk Size: 25 GB
- Network Configuration: NAT with Port Forwarding
- Remote Access: OpenSSH Server

---

## Deployment Steps

1. Installed Oracle VirtualBox.
2. Downloaded Ubuntu Server 24.04 LTS ISO.
3. Created virtual machine with 4GB RAM, 2 CPUs, and 25GB storage.
4. Configured DHCP networking during installation.
5. Installed OpenSSH Server for remote access.
6. Configured NAT port forwarding:
   - Host Port: 2222
   - Guest Port: 22
7. Verified SSH service status using:
   ```bash
   systemctl status ssh
   ```
8. Verified listening port using:
   ```bash
   ss -tulnp | grep 22
   ```
9. Established remote SSH connection via PuTTY.

---

## Issues Encountered & Troubleshooting

**Issue:** Bridged adapter failed to obtain IP address.  
**Resolution:** Switched to NAT configuration with manual port forwarding.

**Issue:** SSH service inactive (dead).  
**Resolution:**
```bash
sudo systemctl start ssh
sudo systemctl enable ssh
```

**Issue:** Connection refused from SSH client.  
**Resolution:** Verified SSH service state, confirmed port 22 listening, and corrected NAT port forwarding configuration.

---

## Skills Demonstrated

- Virtualization deployment and configuration
- Linux server installation and environment setup
- SSH service management and remote access configuration
- NAT networking and port forwarding implementation
- Service verification using `systemctl`
- Network socket inspection using `ss`
- Structured troubleshooting and issue isolation methodology

---

## Next Phase

Proceed to authentication log analysis and simulated security event investigation
