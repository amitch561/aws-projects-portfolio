# 03 - Homelab VPC

I built a VPC with subnets that copy a standard segmented business network, splitting the network into zones based on what its allowed to reach

## Architecture
<img width="1028" height="832" alt="my homelab vpc architecture" src="https://github.com/user-attachments/assets/4616e626-e08d-4fa9-ba35-f2057be7034d" />


## What I built

| Subnet | CIDR | Type | Purpose |
|---|---|---|---|
| homelab-mgmt-1a | 10.10.10.0/26 | Public | Bastion host |
| homelab-web-1a | 10.10.30.0/26 | Public | Nginx Proxy Manager |
| homelab-proxy-1a | 10.10.40.0/26 | Public | Squid forward proxy |
| homelab-tools-1a | 10.10.20.0/26 | Private | Internal tools |

### Security groups


### Route tables


## How it works
