Project 02 – Deploy a Kanban Application Using Docker and Jenkins on AWS

Project Overview

This project demonstrates how to deploy a React-based Kanban Task Manager application using Docker and Jenkins on an AWS EC2 instance.

The project implements a CI/CD workflow in which source code is maintained in GitHub, Jenkins automates the build and deployment process, Docker packages the application into a container, and Docker Hub stores the versioned images.

Project Architecture

Developer
    |
    v
GitHub Repository
    |
    v
GitHub Webhook
    |
    v
Jenkins CI/CD Pipeline
    |
    +---- Checkout Source Code
    |
    +---- Build Docker Image
    |
    +---- Push Image to Docker Hub
    |
    +---- Pull Image on EC2
    |
    +---- Deploy Docker Container
    |
    v
Kanban Application
    |
    v
Browser Access

Technologies Used

AWS EC2 – Cloud server to host Jenkins and Docker

Ubuntu Linux – Server operating system

Docker – Containerization platform

Jenkins – CI/CD automation server

Git and GitHub – Source code management

Docker Hub – Docker image registry

Nginx – Web server for the production application

React, TypeScript and Vite – Frontend technologies

AWS Environment

Cloud Provider: Amazon Web Services

Region: Asia Pacific (Mumbai – ap-south-1)

Compute: EC2 instance

Operating System: Ubuntu

Jenkins URL: http://<EC2-PUBLIC-IP>:8080

Application URL: http://<EC2-PUBLIC-IP>:8081

Replace <EC2-PUBLIC-IP> with the current public IP address of your EC2 instance.

Docker Configuration

The application uses a multi-stage Docker build.

The builder stage installs dependencies and creates the production build.

The final stage copies the production files into an Nginx unprivileged image.

The container runs as a non-root user.

Docker HEALTHCHECK monitors application availability.

Docker Resource Limits

The application container is configured with:

Memory limit: 512 MB

CPU limit: 0.5 CPU

These limits help prevent the container from consuming excessive server resources.

Jenkins CI/CD Pipeline

The Jenkins pipeline contains the following stages:

Checkout: Retrieves the latest source code from GitHub.

Build Docker Image: Creates a Docker image using the Dockerfile.

Push to Docker Hub: Authenticates and pushes the versioned image to Docker Hub.

Deploy on EC2: Pulls the image and deploys the application container.

Health Check: Checks container status and verifies the application response.

The pipeline uses Jenkins credentials to authenticate with Docker Hub.

GitHub Webhook Integration

A GitHub webhook was configured to notify Jenkins when a new commit is pushed.

The Jenkins job uses the GitHub hook trigger to initiate an automatic pipeline build.

A successful webhook-triggered build was demonstrated during project testing.

Operational note: GitHub must be able to reach the Jenkins webhook endpoint for future automatic triggers. Restricting Jenkins port 8080 to a specific IP prevents GitHub from reaching it directly. A secure webhook connectivity solution is required for ongoing automation.

Docker Hub Repository

Docker Hub repository:

https://hub.docker.com/r/vishnup1208/kanban-dashboard

The repository stores versioned Docker images used for deployment.

Application Validation

The following checks were performed:

Docker container running successfully.

Docker container health status checked.

Application returned HTTP 200 OK.

Kanban application opened successfully in a browser.

Docker logs inspected.

Docker resource limits verified using docker inspect.

Container resource usage monitored using docker stats.

Resource Verification Commands

Check container configuration:

sudo docker inspect kanban-app --format='Memory Limit: {{.HostConfig.Memory}} bytes | CPU Limit: {{.HostConfig.NanoCpus}}'

Monitor resource usage:

sudo docker stats --no-stream kanban-app

Check application response:

curl -I http://localhost:8081/

GitHub Repository

https://github.com/vishnup6437-Aws/kanban-dashboard

Key Learning Outcomes

Understanding AWS EC2 deployment.

Installing and configuring Docker on Ubuntu.

Building and running Docker containers.

Creating multi-stage Dockerfiles.

Managing Docker images using Docker Hub.

Configuring Jenkins CI/CD pipelines.

Integrating GitHub webhooks with Jenkins.

Deploying applications through automated pipelines.

Performing application health checks.

Monitoring Docker container resource usage.

Applying CPU and memory limits to containers.

Conclusion

This project demonstrates a practical CI/CD deployment workflow using AWS, Docker, Jenkins, GitHub, and Docker Hub.

It provides hands-on experience with containerization, build automation, image management, application deployment, health validation, and resource monitoring.
