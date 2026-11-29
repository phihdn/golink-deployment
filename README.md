# golink deployment

Deploys [golink](https://github.com/phihdn/golink) and its web portal on a VM with Docker Compose, using the images `phihdn/golink` and `ebvn/bookmark-app-portal` from Docker Hub.

## Architecture

```mermaid
flowchart LR
    client([Client]) -->|":80"| nginx

    subgraph vm [VM, Docker Compose]
        nginx -->|"/"| portal[portal :3000]
        nginx -->|"/api/bookmark_service"| golink[golink API :8080]
        golink --> redis[(Redis)]
    end

    hub[(Docker Hub)] -.->|pull images| portal
    hub -.->|pull images| golink
```

nginx is the only service that publishes a port. It sends `/` to the portal, and sends `/api/bookmark_service/` to the API after removing that prefix. The portal calls the API under that prefix.

## Deploy on a VM

```bash
ssh <user>@<vm-ip>
sudo apt update
sudo apt install -y docker.io docker-compose-v2 git

git clone https://github.com/phihdn/golink-deployment.git
cd golink-deployment
cp golink/env.example golink/.env
sudo docker compose up -d
```

Open port 80 in the VM firewall, then open:

- Portal: `http://<vm-ip>/`
- Swagger UI: `http://<vm-ip>/api/bookmark_service/swagger/index.html`
- Health check: `http://<vm-ip>/api/bookmark_service/health-check`

## Stop

```bash
sudo docker compose down
```
