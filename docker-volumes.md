# Docker Volumes Explained Simply

Delete a container and its data dies with it — unless you use a volume.

## The practical commands
```bash
docker volume create app-data
docker run -d -v app-data:/data my-app
docker volume ls
docker volume inspect app-data
```

- A named volume lives outside the container, so data survives restarts, rebuilds and container deletion.
- Mount it to the folder your app writes to (example above: /data).
- Use bind mounts for local development files; use named volumes for app data like databases and uploads.

Rule of thumb: if losing the container would hurt, the data belongs in a volume.

Urdu mein seekho: Docker, Git, Linux aur DevOps roz asaan alfaaz mein — Pakistan ke beginners ke liye bhi.

Watch the 60-second version: https://www.youtube.com/shorts/2ug7sZVbcpc
More daily DevOps and cyber security: https://www.youtube.com/@CyberShieldProtect
