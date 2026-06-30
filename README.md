# Docker Installation and Networking on AWS EC2

## Assignment Module 09

### Student Information

* **Name:** Miraj Hossain
* **Module:** 09
* **Topic:** Docker Installation and Networking on AWS EC2

---

# Objective

The objectives of this assignment are:

* Install Docker on an AWS EC2 instance.
* Configure Docker to run without using the root user.
* Run the `hello-world` Docker image to verify the installation.
* Demonstrate the following Docker network types:

  * Bridge Network
  * Host Network
  * None Network
  * Custom Bridge Network
* Document all commands, observations, and screenshots.

---

# Environment

| Component        | Details               |
| ---------------- | --------------------- |
| Cloud Provider   | AWS                   |
| Instance Type    | EC2 Ubuntu Server     |
| Operating System | Ubuntu 24.04 LTS      |
| Docker Engine    | Latest Stable Version |

---

# Step 1: Update the System

```bash
sudo apt update
sudo apt upgrade -y
```

**Screenshot**

```
screenshots/01-update-system.png
```

---

# Step 2: Install Docker

Install Docker using the following command:

```bash
sudo apt install docker.io -y
```

Verify the installation:

```bash
docker --version
```

**Screenshot**

```
screenshots/02-docker-version.png
```

---

# Step 3: Enable Docker Service

```bash
sudo systemctl enable docker
sudo systemctl start docker
```

Verify Docker service:

```bash
sudo systemctl status docker
```

**Screenshot**

```
screenshots/03-docker-service.png
```

---

# Step 4: Configure Docker for Non-root User

Add the current user to the Docker group.

```bash
sudo usermod -aG docker $USER
```

Reload the group:

```bash
newgrp docker
```

Verify:

```bash
docker ps
```

**Observation**

Docker commands can now be executed without using `sudo`.

**Screenshot**

```
screenshots/04-non-root-user.png
```

---

# Step 5: Run Hello World Container

Run the official Docker Hello World image.

```bash
docker run hello-world
```

Expected output:

```
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

**Screenshot**

```
screenshots/05-hello-world.png
```

---

# Docker Networking

Display all available Docker networks.

```bash
docker network ls
```

**Screenshot**

```
screenshots/06-network-list.png
```

---

# Bridge Network

## Description

Bridge is Docker's default network. Containers connected to this network communicate through a private virtual network.

Run an Nginx container using the bridge network.

```bash
docker run -dit --name bridge-container --network bridge nginx
```

Inspect the container.

```bash
docker inspect bridge-container
```

**Observation**

The container receives an IP address from the bridge network.

**Screenshot**

```
screenshots/07-bridge-network.png
```

---

# Host Network

## Description

The Host network removes network isolation. The container shares the host machine's network stack.

Run an Nginx container using the host network.

```bash
docker run -dit --name host-container --network host nginx
```

Verify:

```bash
docker ps
```

**Observation**

The container directly uses the host network.

**Screenshot**

```
screenshots/08-host-network.png
```

---

# None Network

## Description

The None network disables all networking. The container only has the loopback interface.

Run a container using the none network.

```bash
docker run -dit --name none-container --network none nginx
```

Verify network interfaces.

```bash
docker exec none-container ip addr
```

**Observation**

Only the `lo` (loopback) interface is available.

**Screenshot**

```
screenshots/09-none-network.png
```

---

# Custom Bridge Network

## Create a Custom Network

```bash
docker network create custom-network
```

Verify:

```bash
docker network ls
```

Run a container inside the custom network.

```bash
docker run -dit --name custom-container --network custom-network nginx
```

Inspect the network.

```bash
docker network inspect custom-network
```

**Observation**

The container is attached to a user-defined bridge network with its own subnet and built-in DNS.

**Screenshot**

```
screenshots/10-custom-network.png
```

---

# Commands Used

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install docker.io -y
docker --version
sudo systemctl enable docker
sudo systemctl start docker
sudo systemctl status docker
sudo usermod -aG docker $USER
newgrp docker
docker ps
docker run hello-world
docker network ls
docker run -dit --name bridge-container --network bridge nginx
docker inspect bridge-container
docker run -dit --name host-container --network host nginx
docker run -dit --name none-container --network none nginx
docker exec none-container ip addr
docker network create custom-network
docker run -dit --name custom-container --network custom-network nginx
docker network inspect custom-network
```

---

# Docker Network Summary

| Network Type  | Description                                                             |
| ------------- | ----------------------------------------------------------------------- |
| Bridge        | Default network used by Docker containers.                              |
| Host          | Shares the host network without isolation.                              |
| None          | Provides no network connectivity except loopback.                       |
| Custom Bridge | User-defined bridge with better isolation and automatic DNS resolution. |

---

# Results

* Docker installed successfully.
* Docker configured for a non-root user.
* Hello World container executed successfully.
* Bridge network tested successfully.
* Host network tested successfully.
* None network tested successfully.
* Custom Bridge network created and verified successfully.

---

# Screenshots

```
screenshots/
├── 01-update-system.png
├── 02-docker-version.png
├── 03-docker-service.png
├── 04-non-root-user.png
├── 05-hello-world.png
├── 06-network-list.png
├── 07-bridge-network.png
├── 08-host-network.png
├── 09-none-network.png
└── 10-custom-network.png
```

---

# Repository Structure

```
Assignment_Module_9/
│
├── README.md
└── screenshots/
    ├── 01-update-system.png
    ├── 02-docker-version.png
    ├── 03-docker-service.png
    ├── 04-non-root-user.png
    ├── 05-hello-world.png
    ├── 06-network-list.png
    ├── 07-bridge-network.png
    ├── 08-host-network.png
    ├── 09-none-network.png
    └── 10-custom-network.png
```

---

# Conclusion

In this assignment, Docker was successfully installed and configured on an AWS EC2 Ubuntu instance. Docker was configured to run without root privileges, the `hello-world` container verified the installation, and all required Docker networking modes—Bridge, Host, None, and Custom Bridge—were demonstrated successfully. The commands, observations, and screenshots provide clear evidence of the completed practical tasks.

