# Scanning

Create targets.txt with target hosts/IPs

```bash
sudo nohup nmap -v -p- --open -T4 --max-hostgroup 1 -sV -sC -O -iL targets.txt -oA nmap &
```