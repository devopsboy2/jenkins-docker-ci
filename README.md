# Jenkins Docker CI

## Overview

This project demonstrates a Jenkins CI pipeline that builds and verifies a Dockerized web application using a custom Jenkins Docker agent.

The goal of this project is to demonstrate practical DevOps skills including Docker, Jenkins, Git, and continuous integration.

---

## Technologies Used

* Jenkins
* Docker
* Dockerfile
* Git
* GitHub
* Linux (Ubuntu WSL)
* Nginx

---

## Project Structure

```
.
├── Dockerfile
├── index.html
└── README.md
```

---

## Docker Image

Build the Docker image:

```bash
docker build -t my-web:v1 .
```

Run the container:

```bash
docker run -d -p 8088:80 my-web:v1
```

Open:

```
http://localhost:8088
```

---

## Jenkins Pipeline

The Jenkins pipeline verifies:

* Docker agent connectivity
* Docker installation
* Docker version
* Running containers

---

## Skills Demonstrated

* Building Docker images
* Running Docker containers
* Jenkins agent configuration
* Docker socket permissions
* Git version control
* Continuous Integration fundamentals

---

## Future Improvements

* Push Docker images to Amazon ECR
* Deploy to Kubernetes
* Automate deployments with Jenkins
* Add monitoring and logging

---

## Author

Atud Akeh
