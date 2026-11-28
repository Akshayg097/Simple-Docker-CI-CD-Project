# Simple Docker CI/CD Project

A simple demonstration of building and deploying a static portfolio website with Docker and Jenkins.

## Overview

This project packages an HTML/CSS/JavaScript portfolio as an nginx container. A Jenkins declarative pipeline checks out the source, verifies the required files, builds a Docker image, and deploys the container on port 80.

The portfolio UI is defined in `index.html` and includes a responsive navigation bar, animated hero section, skills, projects, and contact sections.

## Project Structure

```text
.
├── Dockerfile       # Builds an nginx image containing index.html
├── Jenkinsfile      # Jenkins declarative CI/CD pipeline
├── index.html       # Static portfolio website
└── README.md        # Project documentation
```

## Stack

- **Frontend:** HTML5, CSS, and vanilla JavaScript
- **Web server:** nginx
- **Containerization:** Docker
- **CI/CD:** Jenkins declarative pipeline

## How It Works

1. Jenkins checks out the source repository.
2. The pipeline verifies that `index.html` and `Dockerfile` exist.
3. Docker builds the `mywebsite:latest` image.
4. Jenkins removes an existing `mywebsite-container` if present.
5. The new container starts in detached mode, restarts unless stopped, and publishes port 80.

## Run Locally with Docker

Make sure Docker is installed and running.

```bash
git clone https://github.com/Akshayg097/Simple-Docker-CI-CD-Project.git
cd Simple-Docker-CI-CD-Project
docker build -t mywebsite:latest .
docker run --name mywebsite-container --rm -p 80:80 mywebsite:latest
```

Open [http://localhost](http://localhost) in a browser.

To stop the container:

```bash
docker rm -f mywebsite-container
```

## Run with Jenkins

Jenkins needs Docker access and permission to execute Docker commands.

1. Create a new Pipeline job in Jenkins.
2. Configure the pipeline to use the repository's `Jenkinsfile`, or paste/select it as the Jenkinsfile.
3. Run the build.

The pipeline uses:

- Image name: `mywebsite`
- Container name: `mywebsite-container`
- Host port: `80`

## Notes

- The Jenkins `Clone` stage currently references `https://github.com/Akshayg097/docker-cicd-demo-akshay.git`. Update this URL if the job is intended to clone this repository instead.
- The contact button currently uses a placeholder email address in `index.html`.
