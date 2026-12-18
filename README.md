# DevOps Practical Notes
Companion notes for CyberShield YouTube lessons: https://www.youtube.com/@CyberShieldProtect

## Git essentials
```bash
git status            # what changed?
git add .             # stage everything
git commit -m "msg"   # save a snapshot
git push              # upload to GitHub
git branch feature    # new branch
git checkout feature  # switch branch
git merge feature     # merge into current branch
git stash             # park unfinished work
git log --oneline     # compact history
```

## Docker essentials
```bash
docker build -t myapp .     # build image
docker run -p 8080:80 myapp # run container
docker ps                   # running containers
docker compose up -d        # multi-container app
docker volume ls            # persistent data
```

## Linux essentials
```bash
ls -la        # list with permissions
chmod 755 f   # rwxr-xr-x
top           # live processes
df -h         # disk space
ss -tulpn     # open ports
```

More notes added with every new lesson. Star ⭐ to follow along.
