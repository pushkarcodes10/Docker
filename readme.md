# Docker Learning Repository

This repository documents my hands-on learning experience with Docker through two practical Node.js applications:

- An Express API that demonstrates containerizing a server application and building a multi-stage Docker image.
- A React application created with Vite that demonstrates running a frontend development server inside a container.

The projects use the lightweight `node:22-alpine` base image and show how application source code, dependencies, ports, and startup commands are configured for containers.

## Projects

### Express Application

The `express/` directory contains a small Express server that exposes a root endpoint and returns a Docker welcome message.

- Framework: Express 5
- Runtime: Node.js 22
- Base image: `node:22-alpine`
- Default port: `3000`
- Main file: `index.js`
- Dockerfile: `Dockerfile`

The current Dockerfile uses a two-stage build:

1. The builder stage copies the source and installs dependencies.
2. The production stage copies the application from the builder stage and starts the Node.js server.

The repository also includes `Dockerfile-old`, which represents the earlier single-stage approach. Keeping both Dockerfiles provides a clear example of how the container setup evolved.

### React Application

The `reactDocker/` directory contains a React application built with Vite.

- Library: React 19
- Build tool: Vite 8
- Runtime: Node.js 22
- Base image: `node:22-alpine`
- Development port: `5173`
- Main component: `src/App.jsx`

The Vite configuration listens on `0.0.0.0`, allowing the development server to be reached from outside the container. The Dockerfile installs dependencies and starts Vite with `npm run dev`.

## Docker Concepts Practiced

- Writing Dockerfiles
- Using official Alpine-based Node.js images
- Defining a working directory
- Copying source code and package manifests
- Installing dependencies during image builds
- Exposing application ports
- Running applications as container processes
- Comparing single-stage and multi-stage builds
- Containerizing both backend and frontend applications

## Prerequisites

Install Docker Desktop and verify that Docker is running:

```bash
docker --version
docker info
```

## Run the Express Application

From the repository root:

```bash
docker build -t express-docker ./express
docker run --rm -p 3000:3000 express-docker
```

Open:

```text
http://localhost:3000
```

Stop the container with `Ctrl+C`.

### Run Locally Without Docker

```bash
cd express
npm install
npm start
```

## Run the React Application

From the repository root:

```bash
docker build -t react-docker ./reactDocker
docker run --rm -p 5173:5173 react-docker
```

Open:

```text
http://localhost:5173
```

Stop the container with `Ctrl+C`.

### Run Locally Without Docker

```bash
cd reactDocker
npm install
npm run dev
```

## Useful Docker Commands

List local images:

```bash
docker images
```

List running containers:

```bash
docker ps
```

View container logs:

```bash
docker logs <container-id>
```

Open a shell inside a running container:

```bash
docker exec -it <container-id> sh
```

Stop a running container:

```bash
docker stop <container-id>
```

Remove an image:

```bash
docker rmi <image-name>
```

## Repository Structure

```text
Docker/
├── express/
│   ├── Dockerfile
│   ├── Dockerfile-old
│   ├── index.js
│   └── package.json
├── reactDocker/
│   ├── Dockerfile
│   ├── public/
│   ├── src/
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
└── readme.md
```

## Learning Outcome

This repository helped me understand the Docker workflow for application containerization: creating an image with a Dockerfile, running that image as a container, exposing network ports, and adapting Docker setup for both backend and frontend development environments.