## Deployment Guide for HerzonTEIS Application

This guide details how to deploy the HerzonTEIS monolithic Spring Boot application on an AWS EC2 instance using **Docker Swarm**, **Nginx Proxy Manager (NPM)** for routing, **DuckDNS** for dynamic DNS, and **Certbot** for SSL certificates. The application is accessible at `https://herzon-teis.duckdns.org` (app) and `https://pgadmin.herzon-teis.duckdns.org` (pgAdmin), with unmatched 
subdomains redirecting to the app.

### Table of Contents

- [Prerequisites](#prerequisites)
- [Deployment Steps](#deployment-steps)
    - [1. Clone the Repository](#1-clone-the-repository)
    - [2. Set Up Environment Variables](#2-set-up-environment-variables)
    - [3. Initialize Docker Swarm](#3-initialize-docker-swarm)
    - [4. Deploy the Docker Swarm Stack](#4-deploy-the-docker-swarm-stack)
    - [5. Obtain SSL Certificates](#5-obtain-ssl-certificates)
    - [6. Configure Nginx Proxy Manager](#6-configure-nginx-proxy-manager)
    - [7. Access the Application](#7-access-the-application)
    - [8. Scale the Application](#8-scale-the-application)
    - [9. Certificate Renewal](#9-certificate-renewal)
    - [10. Stop the Deployment](#10-stop-the-deployment)
- [CI/CD with GitHub Actions](#cicd-with-github-actions)
- [Our Deployed Application](#our-deployed-application)
- [Conclusion](#conclusion)

### Prerequisites
- **AWS EC2 Instance**:
  - Instance Type: t3.medium (2 vCPUs, 4 GB RAM).
  - Security Group: Open ports 80 (HTTP), 81 (NPM), 443 (HTTPS), 8080, 5432, 8081, 22 (SSH).
- **Docker and Docker Compose**: Installed on the EC2 instance.
- **GitHub Personal Access Token (PAT)**: With `read:packages`, `write:packages` for GHCR access.
- **DuckDNS Account**: Subdomain `herzon-teis.duckdns.org` configured with API token.
- **GitHub Repository**: `https://github.com/JuanFelipeRestrepoBuitrago/HerzonTEIS`.

### Deployment Steps

#### 1. Clone the Repository
Clone the project repository to your local machine or EC2 instance.

```bash
git clone https://github.com/JuanFelipeRestrepoBuitrago/HerzonTEIS.git
cd HerzonTEIS
```

#### 2. Set Up Environment Variables
The application uses environment variables defined in the `.env`. `.env` file is require. Ensure the following are set in `.env`, you can also see the examples in `.env.example`:

- **App**:
  - `DATABASE_URL`: `jdbc:postgresql://postgres:5432/herzon_db`
  - `DATABASE_USERNAME`: `root`
  - `DATABASE_PASSWORD`: `123`
- **Postgres**:
  - `POSTGRES_USER`: `root`
  - `POSTGRES_PASSWORD`: `123`
  - `POSTGRES_DB`: `herzon_db`
- **pgAdmin**:
  - `PGADMIN_DEFAULT_EMAIL`: `admin@herzon.com`
  - `PGADMIN_DEFAULT_PASSWORD`: `123`

Modify these in `.env` if needed for your production environment.

#### 3. Initialize Docker Swarm
Initialize Docker Swarm on the EC2 instance (single-node for AWS Academy).

```bash
docker swarm init
```

For multi-node setups (not applicable here), join workers:

```bash
docker swarm join --token <generated_token> <manager_ip>:2377
```

#### 4. Deploy the Docker Swarm Stack
Use the provided `docker-compose.yml` to deploy the stack.

```bash
docker stack deploy -c docker-compose.yml herzon-teis
```

The `docker-compose.yml` includes:

```yaml
version: '3.8'

services:
  app:
    image: ghcr.io/juanfeliperestrepobuitrago/herzonteis/herzon_ecommerce:latest
    container_name: herzon_app
    env_file:
      - .env
    deploy:
      mode: replicated
      replicas: 4
      restart_policy:
        condition: on-failure
    depends_on:
      - postgres
    networks:
      - app_network

  postgres:
    image: postgres:16
    container_name: herzon_postgres
    env_file:
      - .env
    deploy:
      mode: replicated
      replicas: 1
      restart_policy:
        condition: on-failure
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - app_network

  pgadmin:
    image: dpage/pgadmin4:latest
    container_name: herzon_pgadmin
    env_file:
      - .env
    deploy:
      mode: replicated
      replicas: 1
      restart_policy:
        condition: on-failure
    networks:
      - app_network

  nginx-proxy-manager:
    image: jc21/nginx-proxy-manager:latest
    container_name: nginx-proxy-manager
    deploy:
      mode: replicated
      replicas: 1
      restart_policy:
        condition: on-failure
    ports:
      - "80:80"
      - "81:81"
      - "443:443"
    environment:
      DB_SQLITE_FILE: "/data/database.sqlite"
    volumes:
      - ./.nginx-proxy-manager/data:/data
      - ./.nginx-proxy-manager/letsencrypt:/etc/letsencrypt
    networks:
      - app_network
    healthcheck:
      test: ["CMD", "curl", "-f", "http://127.0.0.1:81"]
      interval: 1m
      timeout: 10s
      retries: 5

networks:
  app_network:
    driver: overlay
    attachable: true

volumes:
  postgres_data:
```

Verify services:

```bash
docker stack services herzon-teis
```

#### 5. Obtain SSL Certificates
Due to DuckDNS’s single-TXT-record limitation and AWS Academy’s IAM restrictions, use SSL nginx proxy manager for certificate generation.

1. Access NPM at `http://<your-ec2-ip>:81`.
    - **Credentials**: Email: `admin@example.com`, Password: `changeme` (update on first login).
2. Go to the Nginx Proxy Manager dashboard.
3. Click on "SSL Certificates" in the left sidebar.
4. Click on "Add SSL Certificate".
5. Fill the domain names like `your_domain_name.com` and `*.your_domain_name.com`.
6. Fill the Use DNS Challenge section with your DNS provider.
    - Select the DNS provider from the dropdown list.
    - Fill the API key and secret with the credentials of your DNS provider.
    - Fill the propagation time with 120 seconds, if failed, try increasing this time.
7. Accept the terms of service.
8. Click "Save".

#### 6. Configure Nginx Proxy Manager
Access NPM at `http://<your-ec2-ip>:81`.

- **Credentials**: Email: `admin@example.com`, Password: `changeme` (update on first login).
- **Proxy Hosts**:
  - **App**:
    - Domain: `*.your_domain` and `your_domain`
    - Scheme: `http`
    - Forward Hostname: `app`
    - Port: `8080`
    - Enable: Websockets Support
    - SSL: Custom Certificate (`The previously generated certificate`)
    - Enable: Force SSL, HTTP/2 Support
  - **pgAdmin**:
    - Domain: `pgadmin.your_domain`
    - Scheme: `http`
    - Forward Hostname: `pgadmin`
    - Port: `80`
    - Enable: Websockets Support
    - SSL: Custom Certificate (`The previously generated certificate`)
    - Enable: Force SSL, HTTP/2 Support
  - **Nginx Proxy Manager**:
    - Domain: `proxy-manager.your_domain`
    - Scheme: `http`
    - Forward Hostname: `nginx-proxy-manager`
    - Port: `81`
    - Enable: Websockets Support
    - SSL: Custom Certificate (`The previously generated certificate`)
    - Enable: Force SSL, HTTP/2 Support

#### 7. Access the Application
- **App**: `https://herzon-teis.duckdns.org`
- **pgAdmin**: `https://pgadmin.herzon-teis.duckdns.org`
- **NPM**: `https://proxy-manager.herzon-teis.duckdns.org`
- **Unmatched Subdomains**: Redirect to `https://herzon-teis.duckdns.org`
- **API Test**:

```bash
curl -X POST https://herzon-teis.duckdns.org/api/auctions \
  -H "Content-Type: application/json" \
  -d '{"page": 1, "size": 10}'
```

#### 8. Scale the Application
Adjust the number of `app` replicas:

```bash
docker service scale herzon-teis_app=3
```

Verify:

```bash
docker service ls
```

#### 9. Certificate Renewal
Automatically renews every 90 days. Check the NPM dashboard for expiration dates.
You can also manually renew by going to the SSL Certificates section and clicking on the certificate you want to renew.

#### 10. Stop the Deployment
Remove the stack when done:

```bash
docker stack rm herzon-teis
```

### CI/CD with GitHub Actions
The application is built and pushed to GHCR via GitHub Actions.

- **Workflow**: `.github/workflows/docker-release.yml`
- **Trigger**: Push tags (`v*`).
- **Steps**:
  - Build multi-platform image (`linux/amd64`, `linux/arm64`).
  - Push to `ghcr.io/juanfeliperestrepobuitrago/herzonteis/herzon_ecommerce`.
- **PAT**: Stored in `GHCR_PAT` secret with `read:packages`, `write:packages`.

To release a new version:

```bash
git tag v1.0.0
git push origin v1.0.0
```

### Our Deployed Application
- **URL**: [HERZON](https://herzon-teis.duckdns.org)
- **Domain**: `herzon-teis.duckdns.org`
- **Provider**: AWS
- **Instance Type**: t3.medium
- **Specs**: 2 vCPUs, 4 GB RAM
- **Docker Swarm**: 2 nodes (1 manager and 1 worker)
- **Nginx Proxy Manager**: For routing and SSL
- **DuckDNS**: Dynamic DNS for `herzon-teis.duckdns.org`
- **SSL**: Managed by NPM

### Conclusion

This guide provides a comprehensive overview of deploying the HerzonTEIS application on AWS EC2 using Docker Swarm, Nginx Proxy Manager, and DuckDNS. The steps outlined ensure a secure and efficient deployment, allowing for easy scaling and management of the application. Furthermore, we added the information about our successful deployment.