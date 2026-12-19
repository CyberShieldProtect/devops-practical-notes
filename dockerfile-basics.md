# Dockerfile Basics — Practical Notes

A Dockerfile is a recipe that tells Docker how to build your app image, step by step.

## Core instructions
- FROM — base image, e.g. `FROM node:20-alpine`
- WORKDIR — working folder inside the container, e.g. `WORKDIR /app`
- COPY — copy files in, e.g. `COPY package*.json ./`
- RUN — run a command at build time, e.g. `RUN npm install`
- EXPOSE — document the port, e.g. `EXPOSE 3000`
- CMD — default command when the container starts, e.g. `CMD ["node", "index.js"]`

## Example
```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["node", "index.js"]
```

## Build and run
```bash
docker build -t my-app .
docker run -p 3000:3000 my-app
```

## Tips
- Copy dependency files first so Docker layer cache makes rebuilds fast.
- Use a small base image (alpine) for smaller, safer images.
- Add a .dockerignore file so node_modules and .git stay out of the image.

More practical DevOps notes: CyberShield on YouTube (@CyberShieldProtect).
