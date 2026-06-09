# Project V1 Domain + EC2 + DNS

This project ties together a bunch of networking concepts I've been learning: IP addressing, DNS, ports, and basic server hosting. The goal was simple  buy a domain, spin up a server, and make a real webpage load at that domain.

## What I built

A domain (`nginx.saram-khan.site`) that resolves to an EC2 instance running NGINX on AWS. Type the URL into any browser and you get a live web server responding from the cloud.

## Steps I took

### 1. Bought a domain

Registered `saram-khan.site` on Porkbun for $1.96. Switched the nameservers to Porkbun's default so I could manage DNS directly from their dashboard.

### 2. Launched an EC2 instance

Spun up a `t3.micro` Ubuntu 26.04 instance in the Europe (Stockholm) region. When setting up the security group I made sure to open:

 Port 22 (SSH)  so I could connect to the server
 Port 80 (HTTP)  so the web server would be reachable from the internet
 Port 443 (HTTPS)  for future use

The instance came up at public IP `13.60.81.214`.

### 3. Installed and started NGINX

SSH'd into the instance using the key pair I downloaded during setup, then ran:

```bash
sudo apt update
sudo apt install -y nginx
sudo systemctl enable nginx
sudo systemctl start nginx
```

NGINX started cleanly and I verified it was running with `systemctl status nginx`.

### 4. Created the DNS A record

In Porkbun's DNS manager I added:

| Type | Host | Value | TTL |
|------|------|-------|-----|
| A | nginx | 13.60.81.214 | 600 |

This tells the DNS system that `nginx.saram-khan.site` should point to my EC2 instance's IP.

### 5. Waited for propagation and tested

DNS propagation took about 20 minutes. I used `dig nginx.saram-khan.site` to watch for the A record to show up, then opened the domain in a browser and got the NGINX welcome page.

## Screenshots

### EC2 instance running
![EC2 instance running in AWS console](screenshots/ec2-instance-running.png)

### DNS A record in Porkbun
![A record pointing nginx.saram-khan.site to the EC2 IP](screenshots/porkbun-dns-a-record.png)

### DNS propagation confirmed with dig
![dig output showing NOERROR and correct IP in ANSWER SECTION](screenshots/dig-dns-propagation.png)

### NGINX live at nginx.saram-khan.site
![Browser showing NGINX welcome page at the custom domain](screenshots/nginx-domain-browser.png)

## What I learned

The thing that clicked for me here was understanding what an A record actually does  it's just a mapping from a name to an IP address, and once DNS propagates every resolver in the world knows where to send traffic for that name. The EC2 security group is the other piece: even if DNS is perfect, if port 80 isn't open the connection just hangs. Both layers have to be right.
