# Migrating an Nginx Reverse Proxy from VMware to an ASUS AI Board Portainer

**Docker Compose | Nginx | Certbot | Cloudflare DNS-01 | Portainer | Linux | Network Engineering**

## 1. Project overview

In a [previous project](https://github.com/CelestialLarvae/Secure-Homelab-Infrastructure) I setup an Nginx server to distribute FQDNs and TLS certificates to my home network, providing easy access to services like Pihole, removing the need for memorizing every IP address. In this project, I migrated the initial Nginx reverse proxy off an Ubuntu VMware virtual machine to the Docker-capable AI board of an ASUS ROG Rapture GT-BE19000AI router. The goal was to remove the reverse proxy's dependency on the VMware host while preserving HTTPS access to Pi-hole, Jellyfin and PRTG across a segmented home network.

This was my first exposure to YAML and Docker Compose stack configuration. Rather than treating containers as disposable applications configured entirely through a GUI, I learned to describe their configuration declaratively. In addition, I learned to separate persistent data from container lifecycles, and automate certificate maintenance.

The project also builds on my distributed [PRTG monitoring](https://github.com/CelestialLarvae/Distributed-PRTG-Network-Monitoring) work involving subnet segmentation, WireGuard policy routing and persistent firewall scripts. The central principle of this project is to **validate each dependency before proceeding to the next layer**. I wanted to simulate staged implementation as best I could, as preparation for enterprise environments. Each stage tested and validated before moving on. 

### Objectives

- Remove the VMware reverse proxy dependency without disrupting existing services during staging.
- Preserve existing wildcard TLS certificates and DNS-01 renewal configuration.
- Deploy reproducible Nginx and Certbot stacks with persistent named volumes.
- Automate certificate renewal, graceful Nginx reloads and container recovery.
- Preserve network segmentation and avoid unnecessary firewall changes.
- Establish rollback, monitoring and encrypted off-device backups.

### Implementation status

**Status: Completed — production deployment and acceptance testing passed.**

I completed the migration, DNS cutover, application acceptance tests, automated certificate renewal and reload validation, router reboot persistence testing, and encrypted backup and recovery testing. The reverse proxy now operates independently of the original VMware reverse proxy VM. 

The following procedures document how to reproduce the completed project. 

## 2. Architecture
 
```mermaid
flowchart TD
    C[LAN clients] -. DNS query .-> D[Pi-hole DNS]
    D -. AI board IP .-> C
    C -->|HTTPS 443| N[Nginx container on AI board]
    N -->|HTTP 8080| P[Pi-hole]
    N -->|HTTP 8096| J[Jellyfin]
    N -->|HTTP 8443| R[PRTG]
    B[Certbot container] -->|DNS-01| F[Cloudflare and Let's Encrypt]
    B -->|Read/write| V[(Certificate volume)]
    V -->|Read-only| N
    S[(Cloudflare credentials)] -->|Read-only| B
```

| Component | Lab address / setting |
|---|---|
| ASUS router | `192.168.50.1` |
| AI board | `192.168.50.169` |
| Portainer | `https://192.168.50.169:9443` |
| Primary LAN | `192.168.50.0/24` |
| Server subnet | `192.168.52.0/24` |
| Temporary Nginx container | `172.17.0.4/16` |
| Docker bridge gateway | `172.17.0.1` |
| Pi-hole | `192.168.52.83:8080` |
| Jellyfin | `192.168.52.57:8096` |
| PRTG | `192.168.52.57:8443` (HTTP) |
| Original Nginx | Ubuntu, Nginx 1.24.0 |
| Temporary container Nginx | 1.30.8, as reported by `nginx -v` |

Public-facing examples use `lab.example.com` instead of my actual domain. Replace this placeholder everywhere with your own domain, including certificate paths. Private IP addresses are illustrative lab values; adapt them to your network. TLS terminates at Nginx; upstream HTTP traffic is not encrypted, though this will be addressed in a future project. No WAN port forwarding is needed for DNS-01 renewal or LAN-only access.

## 3. Prerequisites and rollback plan

I don't think this project is only useful if your situation is similar to mine. There are procedural, structural and configuration lessons I learned that may be helpful to you. Processes such as compressing linux directories and files into a tarball or building volumes in docker for persistent storage and others can be gleaned from here. That said, the project assumes several prerequisites are already in place.

- Docker-capable AI board with Portainer access and persistent storage; compatible container images for its CPU architecture.
- Existing working Nginx reverse proxy and Certbot wildcard certificate using Cloudflare DNS authentication.
- SSH access to the original VM from the Docker network; verify host fingerprints.
- Administrative access to DNS, router and backend services.
- A DNS server such as Pihole.
  
Tip: Record existing DNS records, configurations and service dependencies before changing anything. Keep the old VM running until the new proxy is validated. If the cutover fails, restore the original DNS records and restart the original Nginx service if necessary.

## 4. Phase 1 — Discover and test the existing environment

On the original VM:

```bash
nginx -v
sudo nginx -t
sudo nginx -T
ls -l /etc/nginx/sites-enabled/
sudo certbot certificates
sudo grep -E 'authenticator|dns_cloudflare_credentials|installer|server' /etc/letsencrypt/renewal/lab.example.com.conf
```

`nginx -T` prints the effective configuration, including included files. Ubuntu uses `sites-available` and `sites-enabled`; the official Docker image typically loads `/etc/nginx/conf.d/*.conf`. Copy the application configuration, not the entire Ubuntu-specific main configuration. Inspect renewal hooks and installer settings; VM-specific hooks must be adapted before running Certbot in Docker.

I deployed a official Nginx container in Portainer, before later deciding to build a Docker Compose stack with YAML instead. The primary reason was to create a persistent, reproducible, and automated production environment rather than a standalone container requiring manual configuration. 

Even so, this allowed me to confirm the AI board had connectivity across subnets.  I used the commands listed here. If required, install diagnostic utilities using the image's package manager.

```sh
nginx -v
ip addr
ip route
curl -I --connect-timeout 5 http://192.168.52.83:8080/admin/
curl -I --connect-timeout 5 http://192.168.52.57:8096
curl -I --connect-timeout 5 http://192.168.52.57:8443
curl -I --connect-timeout 5 http://192.168.52.57:8883
```

### Observed results

<img width="1057" height="597" alt="Screenshot From 2026-12-08 17-31-27" src="https://github.com/user-attachments/assets/78a244b2-58d3-4666-8eb0-be960548d6c7" />
<img width="645" height="137" alt="Screenshot From 2026-12-08 17-31-42" src="https://github.com/user-attachments/assets/4ad322b8-cd06-45cf-90f1-6d68b2e50c18" />

The Docker route table contained a default route via `172.17.0.1` and a directly connected `172.17.0.0/16` network. The successful HTTP tests demonstrated that the existing routing and firewall configuration permitted the required application traffic. I did not need to broadly open firewall rules to resolve ping timeouts. The exact ICMP filtering point was not established. 

Port 8443 is often associated with HTTPS, but port numbers do not determine the protocol. The successful plain HTTP request established the correct `proxy_pass http://...:8443` configuration. A 302 response is not an error in this context; it is an application redirect. Thank you CCNA for teaching me HTTP request codes. I subsequently completed full login, playback and monitoring tests during production acceptance.

## 5. Phase 2 — Prepare the Docker-compatible configuration

At this point I set up the file infrastructure to the directories and configurations that could be compressed and transported over to the new container, rather than rewriting the entire configuration on the new server. At each step files and directories were restricted to only having the maximum level of permissions required to complete the migration. 

On the original VM:

```bash
mkdir -p ~/nginx-migration
chmod 700 ~/nginx-migration
sudo cp /etc/nginx/sites-available/homelab ~/nginx-migration/homelab.conf
sudo nano ~/nginx-migration/homelab.conf
```

Below is a staging copy, not the active Nginx configuration. Use the following example, replacing the domain and addresses as necessary. The TLS protocol directive is placed in the default TLS server to avoid duplicating an HTTP-context directive supplied by the image.

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    '' close;
}
server {
    listen 80 default_server;
    server_name _;
    return 444;
}
server {
    listen 80;
    server_name pihole.lab.example.com jellyfin.lab.example.com prtg.lab.example.com;
    return 301 https://$host$request_uri;
}
server {
    listen 443 ssl default_server;
    server_name _;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_reject_handshake on;
}
server {
    listen 443 ssl;
    server_name pihole.lab.example.com;
    ssl_certificate /etc/letsencrypt/live/lab.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/lab.example.com/privkey.pem;
    location = / { return 302 /admin/; }
    location / {
        proxy_pass http://192.168.52.83:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
    }
}
server {
    listen 443 ssl;
    server_name jellyfin.lab.example.com;
    ssl_certificate /etc/letsencrypt/live/lab.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/lab.example.com/privkey.pem;
    client_max_body_size 20M;
    location / {
        proxy_pass http://192.168.52.57:8096;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_buffering off;
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }
}
server {
    listen 443 ssl;
    server_name prtg.lab.example.com;
    ssl_certificate /etc/letsencrypt/live/lab.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/lab.example.com/privkey.pem;
    location / {
        proxy_pass http://192.168.52.57:8443;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_read_timeout 300s;
    }
}
```

The `map` and upgrade headers support WebSocket connections; Jellyfin's buffering and timeout settings accommodate long-lived streams. Validate this configuration in the target image rather than assuming it is compatible with every Nginx release.

## 6. Phase 3 — Learn Docker Compose and persistent storage

### My first experience with YAML

YAML is a human-readable data serialization format I first encountered when studying for the CCNA. Docker Compose interprets YAML as a declaration of services, networks, volumes and runtime settings. Portainer (calls a Docker Compose deployment a stack. Pulling an image downloads the files needed for an application, while creating a container uses those files to set up an instance of the application that can be started. Deploying a stack describes how one or more containers should run and how they connect to storage and networking.

The prospect of using YAML for a real practical application was an exciting prospect and I look forward to gaining a deeper understanding. I corrected away from deploying just the nginx container because while it seemed simpler to setup initially, the disadvantage became clearer wwhen I deployed a Certbot container. Simply deploying its image resulted in exit code 1. Certbot is a command-line utility, not a continuously running web server. A stack allows me to define its command, renewal loop, credentials, restart policy and shared storage consistently. Automating the config with YAML made long term maintenance much simpler

### My first experience with declarative infrastructure

Pulling an image downloads a packaged application; it does not define a durable deployment. Creating a container from that image adds runtime configuration, but manually selecting settings in a GUI makes it harder to reproduce the same configuration later. A Portainer stack stores a Compose definition describing the desired services, commands, mounts, ports and restart policies. Updating the stack recreates containers as necessary while external volumes retain their data.

This distinction became especially clear with Certbot: its image is a command-line application, not a continuously running web service. Simply pulling and starting it does not establish a renewal schedule. The shell entrypoint and renewal loop turn that one-shot command into an automated maintenance service. 

### YAML syntax lessons

To begin migration, I created a temporary stack that would function to SSH into my existing VM and transfer the relevant files with scp. To transfer configuration files, I needed to install additional utilities, establish SSH connections, extract tarballs, modify file permissions and verify directory structures. Using a temporary container instead of the production stack allowed me to perform these tasks without installing unnecessary software inside the production Nginx container.

Another important consideration here is least privilege. Nginx cannot modify the contents of these volumes. This is intentional because Nginx only needs to read its configuration and certificates. The temporary migration container used read/write access. This allowed me to copy files, extract archives, change ownership and modify permissions without weakening the production Nginx configuration. It also prevented Nginx from needing access to sensitive Cloudflare API credentials

Finally, this keeps the production environment clean, as the temp container was deleted when transfer and testing was completed. This demonstrates one of the fundamental benefits of containerization: containers are replaceable, while persistent data exists independently of the container lifecycle. 

```yaml

services:
  migration:
    image: alpine:3
    container_name: nginx-migration
    command: ["sleep", "infinity"]
    restart: "no"
    volumes:
      - nginx_config:/migration/config
      - nginx_ssl:/migration/ssl
      - certbot_secrets:/migration/secrets
volumes:
  nginx_config:
    external: true
  nginx_ssl:
    external: true
  certbot_secrets:
    external: true
```

| Element | Function |
|---|---|
| `services` | Defines containers to deploy |
| 'migration' |	Assigns a logical service name |
| `image` | Selects the container image and tag |
| `command` | Supplies the runtime command |
| command: sleep infinity |	Keeps the container running indefinitely |
| `entrypoint` | Overrides the image's executable when needed |
| `restart` | 'unless-stopped'automatically recover the container following an unexpected exit or system reboot, |
| `ports` | Publishes host ports to container ports |
| service `volumes` | Maps named storage into container paths |
| top-level `volumes` | Declares the volumes referenced by services |
| `external: true` | Reuses a pre-created volume rather than creating a stack-scoped one |

Alpine Linux is a lightweight Linux distribution designed around simplicity, security and resource efficiency. It is particularly popular in Docker environments because it has a small image size, minimal preinstalled software, low resource requirements and a package manager called apk. It was a good choice for the ASUS AI board because we did not need a full Ubuntu operating system just to transfer and manipulate files.

YAML is indentation-sensitive. Use spaces, not tabs. Top-level keys start at column one, service names have two leading spaces, service properties four, and list entries six. I encountered the error `all collection items must start at the same column` in both the migration and Nginx stacks. Replacing the editor contents with consistently indented plain text and removing blank lines between values resolved the formatting workflow. 

Where Docker Compose CLI is available, validate with `docker compose -f compose.yml config -q` before deployment.

### Create persistent volumes

As mentioned, I built out persistent storage to outlast container removal. This consisted of 5 volumes. In Portainer, select **Volumes → Add volume**, use the local driver and create these exact names. Do not select NFS or CIFS unless intentionally using network storage.

| Volume | Container destination | Purpose / access |
|---|---|---|
| `nginx_config` | `/etc/nginx/conf.d` | Nginx configuration, read-only in production |
| `nginx_ssl` | `/etc/letsencrypt` | Certificates, keys, archive, account and renewal state; Nginx RO, Certbot RW |
| `certbot_work` | `/var/lib/letsencrypt` | Certbot working state, RW |
| `certbot_logs` | `/var/log/letsencrypt` | Persistent renewal diagnostics, RW |
| `certbot_secrets` | `/root/.secrets/certbot` | Cloudflare credentials, RO in Certbot |

Portainer's Volumes section will show assigned host paths such as `/home/docker/volumes/nginx_config/_data`. This is normal. The container destination for files used by Nginx is assigned later in Compose, not in the volume creation form. A mapping `nginx_config:/etc/nginx/conf.d:ro` means volume name, destination path, read-only access. Docker manages the physical path. Named volumes survive container recreation. I verified persistence through container restarts and a router reboot; firmware upgrades remain a separate maintenance risk.

## 7. Phase 4 — Back up the original files and validate permissions

On the original VM it is time to place compressed tarball (the equivalent of a zip file on windows) backups of the relevant config files into a migration folder. We will use this directory to pull those files over SSH from the migration container. (use your actual credentials path): 

```bash
sudo tar -czf ~/nginx-migration/nginx-config.tar.gz -C /etc nginx
sudo tar -czf ~/nginx-migration/letsencrypt.tar.gz -C /etc letsencrypt
sudo tar -czf ~/nginx-migration/cloudflare-credentials.tar.gz -C /root/.secrets/certbot cloudflare.ini
sudo chown "$(id -u):$(id -g)" ~/nginx-migration ~/nginx-migration/*
chmod 700 ~/nginx-migration
chmod 600 ~/nginx-migration/*
ls -ld ~/nginx-migration
ls -l ~/nginx-migration/
tar -tzf ~/nginx-migration/letsencrypt.tar.gz | head -20
tar -tzf ~/nginx-migration/cloudflare-credentials.tar.gz
test -r ~/nginx-migration/homelab.conf && echo "Read access OK"
```
| File	| Purpose	| Destination |
|---|---|---|
| homelab.conf |	Reverse proxy configuration	| nginx_config volume |
| nginx-config.tar.gz	| Complete backup of the original Nginx configuration	| Backup storage |
| letsencrypt.tar.gz |	Certificates, private keys, renewal configurations and account information |	nginx_ssl volume |
| cloudflare-credentials.tar.gz |	Cloudflare API authentication credentials |	certbot_secrets volume |

`tar -c` creates, `-z` compresses, `-f` names the archive, `-C` changes the source directory, and `-t` lists archive members without extracting them. Preserve the complete Let's Encrypt tree because `live` contains symbolic links to `archive`. The credential archive should contain `cloudflare.ini` at its root; the certificate archive should begin with `letsencrypt/`. Do not dereference symlinks unnecessarily.

`chown` changes ownership; `chmod 700` allows only the directory owner to traverse/read/write it, and `chmod 600` restricts file access to the owner. `$(id -u)` and `$(id -g)` substitute the current user's numeric identifiers. These commands assume the current user is the intended SCP user and the directory contains only staged files. Never use `chmod 777` to fix a secret-file transfer.

The `test` command returns a status code. `&&` runs the next command only on success. `echo` produces a human-readable checkpoint, not an independent validation. `test -r` checks readability; `test -s` checks nonempty files; neither proves certificate validity. Check `echo $?` immediately after a command to inspect its exit status (zero normally means success). Avoid printing credential contents with `cat`.

## Configuration, Certificate, and Credential Migration

A critical component of this project was identifying and migrating the configuration and persistent application data required to reproduce the original Nginx and Certbot environment.

Rather than copying the entire native Ubuntu Nginx installation into a Docker container, I identified the application-specific configuration files and separated them from operating-system-dependent configuration. The official Nginx Docker image provided its own base configuration, while my custom reverse proxy configuration was migrated into a dedicated persistent Docker volume.

I transferred the complete Let's Encrypt directory to preserve the existing certificate chain, private keys, symbolic links, certificate archives, ACME account information, and renewal configurations. Understanding the relationship between the `live` and `archive` directories was particularly important because copying only the active certificate directory could result in broken symbolic links and Nginx startup failures.

Cloudflare authentication credentials were transferred separately and stored in a restricted persistent volume. This allowed Certbot to perform automated DNS-01 domain validation without exposing sensitive API credentials to the Nginx container.

Throughout the migration, I validated file ownership, permissions, archive contents, symbolic links, and file accessibility before proceeding to production deployment. Commands such as `ls -la`, `chmod`, `chown`, `tar -tzf`, `test -r`, `test -s`, and conditional `echo` statements provided incremental confirmation that each stage of the migration was successful.

One troubleshooting challenge involved an incorrect Certbot credentials mount path. Although the Docker Compose YAML was syntactically valid, a missing forward slash caused Certbot to search for its credentials in a nonexistent directory. Inspecting the container filesystem and volume mappings allowed me to identify and correct the problem before successfully validating certificate renewal.

The resulting architecture separates application configuration, certificate storage, authentication credentials, working data, and operational logs into dedicated persistent volumes. This design supports least-privilege access, reproducible deployment, automated certificate management, container replacement, and disaster recovery.

By preserving the complete certificate management environment rather than merely transferring individual certificates, I successfully implemented an automated HTTPS reverse proxy infrastructure that operates independently of the original VMware host.

## 8. Phase 5–6 — Securely transfer data to Docker volumes

A temporary helper stack avoids requiring direct SSH access to the AI board or exposing an unauthenticated file server. It has no published ports and only the volume access needed for migration.

The process at this point was to enable ssh on the temp stack, create a migration directory and pull the files using scp. Deploy via **Stacks → Add stack**. 
On the VM, verify `systemctl status ssh`, `hostname -I`, `whoami`, and if needed obtain the host fingerprint with `sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`. In the helper console (`/bin/sh`, root):

```sh
apk add --no-cache openssh-client tar
ls -la /migration/
mkdir -p /tmp/transfer
chmod 700 /tmp/transfer
umask 077
scp USER@VM_IP:nginx-migration/homelab.conf /tmp/transfer/
scp USER@VM_IP:nginx-migration/letsencrypt.tar.gz /tmp/transfer/
scp USER@VM_IP:nginx-migration/cloudflare-credentials.tar.gz /tmp/transfer/
ls -lh /tmp/transfer/
```

Replace `USER` and `VM_IP`. Verify the host fingerprint before accepting it. Use the VM's authorized SSH authentication method. 

### Troubleshooting: SCP permission denied

The SSH connection and password authentication succeeded, but SCP reported `remote open "nginx-migration/homelab.conf": permission denied`. This narrowed the failure to remote file access rather than networking. 

```bash
whoami
id
sudo ls -ld ~/nginx-migration
sudo ls -la ~/nginx-migration/
namei -l ~/nginx-migration/homelab.conf
```

Correct the staged ownership and permissions as in Phase 4. In my case, I'd changed the permissions for the directory only, and forgotten to change permissions for the files/subdirectories inside.  rename the file only if it actually has the incorrect name. Test readability as the SCP user, not with sudo. Retry SCP. The original active configuration is unaffected.

### Populate the volumes

In the helper console, inspect archive member names before extraction. Only extract trusted archives into the intended empty volumes.

```sh
cp /tmp/transfer/homelab.conf /migration/config/homelab.conf
chmod 644 /migration/config/homelab.conf
rm -f /migration/config/default.conf
tar -tzf /tmp/transfer/letsencrypt.tar.gz | head -20
tar -xzpf /tmp/transfer/letsencrypt.tar.gz --strip-components=1 -C /migration/ssl
tar -tzf /tmp/transfer/cloudflare-credentials.tar.gz
tar -xzpf /tmp/transfer/cloudflare-credentials.tar.gz -C /migration/secrets
chown root:root /migration/secrets/cloudflare.ini
chmod 700 /migration/secrets
chmod 600 /migration/secrets/cloudflare.ini
ls -la /migration/config/ /migration/secrets/
ls -la /migration/ssl/live/lab.example.com/
test -s /migration/ssl/live/lab.example.com/fullchain.pem && echo "Certificate present"
test -s /migration/ssl/live/lab.example.com/privkey.pem && echo "Private key present"
test -r /migration/secrets/cloudflare.ini && echo "Credentials readable"
```

`--strip-components=1` removes the archive's leading `letsencrypt/` directory. `-p` preserves permissions during extraction. A wrong archive layout can silently produce an extra directory level, so list the archive first and verify the resulting paths. The certificate checks follow symlinks and help identify broken links. Do not proceed if any checkpoint fails.

After verification, remove `/tmp/transfer` and delete the helper stack, **not the external volumes**. Retain the protected original backup until recovery is verified.

## 9. Phase 7 — Deploy Nginx

Stop the temporary test Nginx container to avoid host port conflicts; keep the original VMware service running. Deploy a stack named `homelab-nginx`:

```yaml
services:
  nginx:
    image: nginx:stable
    container_name: homelab-nginx
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - "nginx_config:/etc/nginx/conf.d:ro"
      - "nginx_ssl:/etc/letsencrypt:ro"
volumes:
  nginx_config:
    external: true
  nginx_ssl:
    external: true
```

Exposing a port in image metadata is not the same as publishing it on the host. These mappings make the AI board's ports 80 and 443 available to clients. Do not forward them from the WAN unless explicitly required and secured. Restrict access using appropriate network policy. The internal container IP is not a stable DNS target.

In the new container:

```sh
nginx -t
ls -la /etc/nginx/conf.d/
ls -la /etc/letsencrypt/live/lab.example.com/
```

If the container cannot start, inspect **Containers → homelab-nginx → Logs** in Portainer. Look for missing certificates, duplicate directives, invalid configuration or bind errors. If necessary use a temporary validation container with the same image and read-only volumes but no published ports. The moving `stable` tag is convenient; record the tested image digest and pin it for reproducibility.

### Test HTTPS before DNS cutover

From a client (use `curl.exe` in Windows PowerShell):

```bash
curl -I --resolve pihole.lab.example.com:443:192.168.50.169 https://pihole.lab.example.com
curl -I --resolve jellyfin.lab.example.com:443:192.168.50.169 https://jellyfin.lab.example.com
curl -I --resolve prtg.lab.example.com:443:192.168.50.169 https://prtg.lab.example.com
```

`--resolve` overrides DNS for a single request while preserving the hostname and TLS SNI. Do not use `-k`; certificate trust and hostname verification are part of the test. Test application logins and streaming separately. This isolates the new proxy from DNS changes and enables rollback without downtime to the old proxy.

## 10. Phase 8 — Automate certificate renewal

Deploy `homelab-certbot` using the following stack. The renewal loop checks every 12 hours and logs failures. Certbot renews only when appropriate; the loop does not request a new certificate every time. Inspect existing renewal hooks first, especially those that reference the old VM's Nginx installation.

```yaml
services:
  certbot:
    image: certbot/dns-cloudflare:latest
    container_name: homelab-certbot
    restart: unless-stopped
    entrypoint: ["/bin/sh", "-c"]
    command:
      - |
        while true; do
          certbot renew --non-interactive || echo "ERROR: renewal failed" >&2
          sleep 43200
        done
    volumes:
      - "nginx_ssl:/etc/letsencrypt"
      - "certbot_work:/var/lib/letsencrypt"
      - "certbot_logs:/var/log/letsencrypt"
      - "certbot_secrets:/root/.secrets/certbot:ro"
volumes:
  nginx_ssl:
    external: true
  certbot_work:
    external: true
  certbot_logs:
    external: true
  certbot_secrets:
    external: true
```

Cloudflare DNS-01 authentication creates a temporary DNS TXT record to prove domain control. It supports wildcard certificates without inbound HTTP challenges. Use a narrowly scoped Cloudflare token with DNS edit and necessary zone read access for the relevant zone. 

### Troubleshooting: missing credentials

The dry run reported `file not found: /root/.secrets/certbot/cloudflare.ini`. Inside the container `/root` contained `.ash_history` and `.cache`, but no `.secrets` directory. Inspecting the mounts revealed the actual root cause: a missing slash in the Compose destination.

```text
Incorrect: /root.secrets/certbot
Correct:   /root/.secrets/certbot
```

This was a path mapping error, not a missing API token. Edit the stack, correct the destination, update it and reconnect to the recreated container. Do not recreate the volume or generate new credentials unnecessarily.

```sh
ls -la /root/.secrets/certbot/
mount | grep -E 'letsencrypt|certbot|secrets'
grep -E 'authenticator|dns_cloudflare_credentials' /etc/letsencrypt/renewal/lab.example.com.conf
test -r /root/.secrets/certbot/cloudflare.ini && echo "Credentials accessible"
certbot certificates
certbot renew --dry-run
```

The renewal configuration should identify `dns-cloudflare` and the exact credentials path. The dry run uses Let's Encrypt staging and should report successful simulated renewals. It does not replace the production certificate or prove future scheduled execution. Avoid running a manual renewal concurrently with the background loop; if Certbot reports a lock, wait for the current invocation to finish. Check Portainer logs and `/var/log/letsencrypt/letsencrypt.log` for details. A running container alone is not evidence of successful renewal.





## 11. Phase 9 — Automate Nginx reloads and recovery

Certificate renewal updates files on disk, but Nginx must reload to serve the new certificate. Add the following `command` property to the Nginx service at the same indentation as `image` (retain the other settings):

```yaml
    command:
      - /bin/sh
      - -c
      - |
        (while sleep 21600; do
          nginx -t && nginx -s reload || echo "ERROR: Nginx reload failed" >&2
        done) &
        exec nginx -g 'daemon off;'
```

The shell starts a background loop that waits six hours, validates the configuration and gracefully reloads Nginx. `exec` replaces the foreground shell with Nginx so the master process receives container signals. This simple periodic approach avoids granting Certbot access to the privileged Docker socket. The tradeoff is a delay of up to six hours before a renewed certificate is served, and periodic reloads even when no certificate changed. A supervised scheduler or renewal-triggered reload can be a future enhancement.

Test manually with `nginx -t && nginx -s reload`, then observe logs after the scheduled interval. The manual command does not prove the loop is running. Verify `restart: unless-stopped` on both services and reserve the AI board IP in the ASUS DHCP settings if applicable. Containers intentionally stopped may remain stopped after reboot.

| Automation | Trigger | Validation |
|---|---|---|
| Certificate renewal | Every 12 hours | Dry run, scheduled logs, actual production renewal |
| Graceful Nginx reload | Every 6 hours | Configuration test, scheduled reload logs, served certificate |
| Container recovery | Docker daemon restart | Restart and router reboot tests |
| Existing router scripts | Router/service startup | Verify routing and firewall behavior after reboot |
| Backups | Recommended weekly / after changes | Off-device encrypted archive and restore test; scheduling is future work |

### Completed automation validation

I validated the manual reload, observed the scheduled reload, completed a production certificate renewal and verified the certificate served by Nginx. The restart and router reboot tests confirmed that the configured services and persistent data recovered without manually rebuilding the containers.

For readers reproducing the project, compare the certificate on disk with the certificate actually presented to a client. Run the first command in the Nginx container if OpenSSL is installed, and the second from a Linux client:

```sh
openssl x509 -in /etc/letsencrypt/live/lab.example.com/fullchain.pem -noout -serial -dates -fingerprint -sha256
openssl s_client -connect 192.168.50.169:443 -servername prtg.lab.example.com </dev/null | openssl x509 -noout -serial -dates -fingerprint -sha256
```

Matching fingerprints confirm that the proxy is serving the certificate on disk. Also test HTTPS with curl without disabling trust checks. A dry run, a successful renewal and a successful reload are three distinct checkpoints. Do not force repeated production renewals simply to test the scheduler.

## 12. Phases 10–13 — Cutover, acceptance and rollback

1. Record existing Pi-hole local DNS records. Change the three proxy hostnames to `192.168.50.169`, not the container bridge IP. Do not change unrelated public DNS or WAN forwarding.
2. Flush client DNS (`ipconfig /flushdns` on Windows, `sudo resolvectl flush-caches` on systemd-resolved Linux). Check `nslookup prtg.lab.example.com 192.168.52.83` and normal client resolution.
3. Test all HTTPS endpoints without `--resolve`; verify HTTP-to-HTTPS redirects, browser certificate trust, Pi-hole login and query logs, Jellyfin playback and seeking, PRTG device tree and sensor updates. Check remote probe status independently; TCP 23560 is not proxied by these HTTP servers.
4. Stop original Nginx with `sudo systemctl stop nginx`; repeat tests. If successful, disable it with `sudo systemctl disable nginx`. Inspect `systemctl list-timers --all | grep -i certbot` and disable the old renewal timer if it is no longer needed (for example `sudo systemctl disable --now certbot.timer`). Snap or cron installations may differ. Avoid concurrent renewal from both hosts.
5. Shut down the VM only if no other services depend on it. Keep it available for rollback. Verify the VMware host can be powered off without affecting required backend services.
6. Restart both containers, verify volumes and application functionality. During a maintenance window reboot the ASUS router and verify the AI board IP, Portainer, Nginx, Certbot, DNS, WireGuard routing, firewall scripts and PRTG remote probe connectivity.

**Completed outcome:** I passed the production cutover and application checks, retired the original reverse proxy, and verified service recovery following container restarts and router reboot.

Rollback: start the original VM and Nginx, restore the recorded DNS addresses, flush caches and verify HTTPS. If reverting permanently, restore the original renewal schedule and stop the new one. Keep certificate copies secure. Do not delete the original VM until acceptance and recovery testing are satisfactory.

## 13. Phase 14 — Monitor the deployment with PRTG

Use a probe that can reach the AI board and resolve local DNS. Monitor TCP 443 and 9443, HTTP Advanced sensors for each hostname, and an SSL Certificate sensor for certificate expiry. Configure redirects appropriately. ICMP monitoring is optional where firewalls block it. Suggested expiry thresholds: warning at 30 days, error at 15 days. Monitor from an independent probe where possible; a failed PRTG server cannot reliably report its own outage.

I completed the monitoring acceptance checks as part of the final deployment.

## 14. Phase 15 — Backup and disaster recovery

Export Portainer settings using its built-in password-protected backup option where available. Save both Compose files separately. Portainer's configuration backup is not a backup of application volume contents. Export ASUS settings, copy `/jffs/scripts/` separately (including `firewall-start` and `services-start`), and export Pi-hole Teleporter configuration. Protect all exports as sensitive data.

For Docker data, deploy a temporary `homelab-backup` stack:

```yaml
services:
  backup:
    image: alpine:3
    container_name: homelab-backup
    command: sleep infinity
    restart: "no"
    volumes:
      - "nginx_config:/source/nginx_config:ro"
      - "nginx_ssl:/source/nginx_ssl:ro"
      - "certbot_work:/source/certbot_work:ro"
      - "certbot_logs:/source/certbot_logs:ro"
      - "certbot_secrets:/source/certbot_secrets:ro"
volumes:
  nginx_config:
    external: true
  nginx_ssl:
    external: true
  certbot_work:
    external: true
  certbot_logs:
    external: true
  certbot_secrets:
    external: true
```

In the helper shell, install utilities and prepare protected storage. Stop Certbot after confirming no renewal is in progress, and avoid configuration edits during the backup. Nginx can continue serving traffic.

```sh
apk add --no-cache openssh-client tar gnupg
mkdir -p /backup
chmod 700 /backup
umask 077
ls -la /source/
archive=/backup/homelab-volumes-$(date +%Y%m%d-%H%M%S).tar.gz
tar -czf "$archive" -C /source .
tar -tzf "$archive"
```

Restart Certbot immediately after the archive is created, even if backup creation fails. Confirm archive contents include all five directories, certificate symlinks and credential file. Encrypt before transfer:

```sh
export GPG_TTY=$(tty)
gpg --symmetric --cipher-algo AES256 "$archive"
# Verify decryption and archive readability; both commands must succeed.
gpg --output /backup/verify.tar.gz --decrypt "$archive.gpg" && tar -tzf /backup/verify.tar.gz
sha256sum "$archive.gpg"
scp "$archive.gpg" USER@BACKUP_HOST:homelab-backups/
```

The backup host needs an SSH server and a protected destination directory. Verify its host fingerprint. Compare the encrypted archive hash at the destination, decrypt and test the archive there. Keep the passphrase in a password manager. Remove temporary plaintext and encrypted copies from the helper after verification and delete the helper stack without deleting external volumes. Plaintext deletion is not guaranteed secure erasure on flash storage; use encrypted storage and minimize temporary copies.

### Restore test

On an isolated compatible Docker host, create five empty volumes and mount them read/write under `/restore/<volume-name>` in a temporary helper. Securely transfer and decrypt the trusted backup in a protected directory. Inspect archive member names, then extract as root using `tar -xzpf backup.tar.gz -C /restore`. Verify certificate links, configuration and credential permissions. Deploy the saved stacks using test ports or an isolated network; disable the production renewal loop in the test environment to avoid duplicate issuance. Run `nginx -t`, certificate and HTTPS checks, and only then plan production recovery. A successful archive listing is not equivalent to a successful restoration.

I completed the encrypted off-device backup and recovery acceptance testing. This establishes recoverability in addition to archive readability.

Recommended cadence: weekly Docker backups, after certificate renewal or configuration changes, and quarterly restore tests. Keep at least one encrypted copy off the AI board. Backup scheduling and automated secure transfer are future enhancements, not completed features of this migration.

### Backup verification checkpoints

For reproduction, verify the encrypted archive checksum at both ends of the SCP transfer, and verify decryption and extraction before deleting temporary copies. Retain the saved Compose files alongside the archive. The archive alone does not describe the container runtime configuration. Keep router exports, Pi-hole exports and credentials in protected storage, not in the public repository.

## 15. Troubleshooting summary

| Symptom | Evidence / diagnostic | Resolution or next action |
|---|---|---|
| Ping timeout | HTTP 302 from all active upstreams | Do not change firewall solely for ICMP; investigate only if needed |
| PRTG 8883 timeout | HTTP 8443 returns `/index.htm` redirect | Use confirmed HTTP 8443 upstream |
| YAML collection error | Editor flags command/restart or list indentation | Replace with consistently indented plain text; validate Compose |
| Certbot exit 1 | Container logs | Supply correct runtime command and mounts; exact initial error not recorded |
| SCP remote open denied | Authentication succeeds; inspect owner/path | Correct staged ownership, 700/600 permissions and filename |
| Missing certificate after extraction | `tar -tzf`, `ls -la`, `test -s` | Correct archive layout and preserve symlinks |
| Cloudflare file not found | Inspect mounts and `/root` | Correct `/root.secrets/certbot` to `/root/.secrets/certbot` |
| Nginx startup failure | Portainer logs, `nginx -t` | Check config syntax, certificate paths and published port conflicts |
| 502/504 | Curl upstream from container, error logs | Diagnose upstream listener, protocol, routing and firewall |
| DNS still points to VM | Direct DNS query and client query differ | Correct records or flush cache; check client resolver |
| Renewed certificate not served | Compare disk and served certificate | Validate reload loop and gracefully reload |

## 16. Why testing each step matters

The most valuable skill developed was narrowing a fault domain using evidence. I tested network connectivity before copying certificates, permissions before SCP, archive layout before extraction, volume paths before renewal, and HTTPS before DNS cutover. Each checkpoint reduced the number of possible causes for subsequent failures. Logs provided application-level evidence that a container's status alone could not supply. Exit statuses and conditional `echo` messages provided simple repeatable checks. This approach avoids speculative firewall changes, excessive permissions and unnecessary credential rotation.

### Repeatable validation pattern

```sh
if test -r /root/.secrets/certbot/cloudflare.ini; then
    echo "PASS: credential file is readable"
else
    echo "FAIL: inspect mount path and permissions" >&2
fi
```

Run this in the Certbot container. A conditional message is useful because it reports the result of a real test rather than merely printing a success message. Readability must still be followed by the renewal dry run. Similarly, `tar -tzf` verifies that an archive can be listed, `ls -l` exposes ownership and permissions, and `nginx -t` validates configuration before reload. Use Portainer logs and persistent Certbot logs to investigate failures at the relevant layer. Never print credential contents for debugging.

### Final acceptance checklist — completed

- [x] All three HTTPS endpoints validate without bypassing TLS trust.
- [x] Full application functions and PRTG remote probe status verified.
- [x] Certificate dry run succeeds and scheduled renewal logs reviewed.
- [x] Automatic Nginx reload observed; first production renewal and served certificate verified.
- [x] DNS cutover and rollback documented.
- [x] Original VMware reverse proxy stopped; backend dependencies checked.
- [x] Router reboot and persistent volumes verified.
- [x] PRTG sensors and alerts configured.
- [x] Encrypted off-device backups created and test restoration completed.

## 17. Conclusion

This project demonstrates practical network engineering and infrastructure administration: segmented network connectivity, TCP versus ICMP troubleshooting, reverse proxy design, TLS lifecycle management, Linux permissions, secure file transfer, declarative YAML configuration, Docker persistent storage, and automated service maintenance. My first experience with YAML was not simply learning syntax; it was learning to express infrastructure as reproducible configuration and diagnose the consequences of small configuration errors.

The completed deployment reduces routine manual certificate maintenance and removes the need for a dedicated VMware reverse proxy VM. I verified scheduled reloads, production renewal, persistent storage, reboot recovery and backup recovery. The project demonstrates a complete infrastructure lifecycle: discovery, migration, validation, automation, monitoring and disaster recovery.

The most significant learning outcome was moving from manually configured applications to reproducible infrastructure. A stack now defines how services start, where their data lives, how credentials are isolated and how maintenance runs without routine intervention. Backup scheduling remains a separate potential enhancement; the completed manual backup procedure is not represented as an unattended backup service.

### Further reading

- [Docker Compose specification](https://docs.docker.com/compose/compose-file/)
- [Docker volumes](https://docs.docker.com/engine/storage/volumes/)
- [Nginx documentation](https://nginx.org/en/docs/)
- [Certbot documentation](https://eff-certbot.readthedocs.io/)
- [Certbot Cloudflare plugin](https://certbot-dns-cloudflare.readthedocs.io/)
- [Let's Encrypt challenge types](https://letsencrypt.org/docs/challenge-types/)
- [Portainer documentation](https://docs.portainer.io/)

These are reference links for readers; this guide is based on the recorded lab migration, completed acceptance testing and reproducible procedures, not a fresh verification of current vendor interfaces.

