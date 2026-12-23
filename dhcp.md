# DHCP Explained Simply for Beginners
DHCP automatically gives your device an IP address, subnet mask, default gateway and DNS server. Without it, every device would need manual network settings.
## The DORA process
1. **Discover** — device broadcasts: is there a DHCP server?
2. **Offer** — server offers an available IP address.
3. **Request** — device asks to use that address.
4. **Acknowledge** — server confirms the lease.
## Practical checks
- Windows: `ipconfig /all` shows DHCP server and lease times.
- Linux: `ip addr` and check your network service lease.
- If you see a 169.254.x.x address, DHCP failed and the device self-assigned an address.
Watch the 60-second version: https://youtube.com/shorts/yij0GiBJURc
More DevOps, Linux, Docker, Kubernetes, networking and cyber security tutorials for beginners: https://youtube.com/@CyberShieldProtect
