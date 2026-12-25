# Dockerized Web Application

## Project Overview
This project demonstrates how to containerize a simple web application using Docker and Docker Compose.

## Objectives
- Create a custom Docker image.
- Run a web application inside a Docker container.
- Understand Docker networking.
- Use Docker volumes for persistent storage.
- Deploy the application using Docker Compose.
- Push the Docker image to Docker Hub.

## Technologies Used
- Docker
- Docker Compose
- Nginx
- HTML
- CSS
- AWS EC2
- Docker Hub
- GitHub

## Project Structure
- Dockerfile
- docker-compose.yml
- index.html
- style.css
- README.md

## Docker Image
Docker Hub: https://hub.docker.com/r/sakshiraktate/my-docker-webapp

## Docker Commands
- docker build -t my-docker-webapp:v1 .
- docker run -d --name my-web-container -p 8080:80 my-docker-webapp:v1
- docker network create my-web-network
- docker volume create my-web-volume
- docker compose up -d --build
- docker push sakshiraktate/my-docker-webapp:v1

## Deployment
The web application was deployed on AWS EC2 using Docker and Docker Compose.

## Author
Sakshi Raktate
