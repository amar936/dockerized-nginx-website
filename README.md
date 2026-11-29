# Dockerized NGINX Website

## Project Overview
A custom HTML website built and deployed using Docker and NGINX.

## Tools & Technologies
- Docker
- NGINX
- HTML

## Files
- `index.html`: the website page
- `Dockerfile.txt`: instructions to build the Docker image (NGINX serving index.html)

## How to Run
1. Install Docker Desktop.
2. Clone this repository and open a terminal in the project folder.
3. Build the image:
   `docker build -f Dockerfile.txt -t nginx-website .`
4. Run the container:
   `docker run -d -p 8080:80 nginx-website`
5. Open http://localhost:8080 in your browser.

## What I Learned
- Writing a Dockerfile
- Building and running a Docker image
- Serving a static website with NGINX
- Port mapping between host and container
